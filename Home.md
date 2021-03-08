Планируется создание игры-стратегии для 2 игроков, играющих по локальной сети, с простой 2D-графикой. Реализация будет происходить на языке программирования Python. Для поддержки графики будут использоваться библиотеки Gtk и Cairo, для работы с сетевым соединением - модуль socket. 

 

Суть игры - есть карта, на ней 12 баз, разбросанных случайно. Изначально у каждого игрока есть по 1 отряду, состоящему из единственного солдата. Игровой процесс состоит из ходов. За ход у каждого игрока есть 10 действий. Действием может быть перемещение на 1 клетку на карте, атака отряда противника, захват базы. Бои происходят автоматически, побеждает сильнейший отряд. Если база пуста, захват ее игроком происходит безболезненно для отряда. Иначе ему необходимо победить гарнизон базы. На базе можно купить в отряд новых солдат, разделить отряд на несколько. Игрок может переключаться между отрядами, это также отнимает одно действие. Каждый ход база, принадлежащая игроку, приносит деньги. Победа происходит, когда все базы принадлежат одному из игроков. 

 

Ниже приведен набросок ООП-архитектуры приложения. 

 

class Game 

-self.network: Network 

-self.window: Window 

-self.map: Map 

-self.protagonist: Player 

-self.antagonist: Player 

 

+__init__(self) 

Первичная инициализация приложения. Создаёт объекты self.map, self.window, self.network отвечающие за карту, окно и сеть соответственно. Создаёт self.protagonist и self.antagonist. 

 

 

----------------------------------------- 

 

class Graphics – depends on the library 

 

 

class Window 

 

-self.game: Game 

-self.graphics: Graphics 

-self.screen: Screen 

 

+__init__(self, game) 

Выполняет инициализацию графической библиотеки, запуск основного цикла окна. 

 

+set_current_screen(self, new_screen) 

Заменяет текущий экран (он получает сообщения и его отрисовывает окно) на переданного в качестве аргумента. 

 

+draw(self) 

Функция рисования, которая знает, что и как рисовать. В зависимости от типа текущего экрана, рисует его необходимым образом. 

 

+keyboard_press(self, key) 

Отправляет инфо о нажатии экрану. 

 

------------------------------------ 

 

class Network 

 

-self.game: Game 

-self.subscriber: Map 

-self.socket: socket.socket 

 

+__init__ (self, game, subscriber) 

  Создаёт сокет необходимым образом. В отдельном потоке запускает listen для прослушивания сокета, ставит self.needs_to_listen = True. В качестве параметра конструктора передается subscriber. 

 

+send(self, message) 

Отправляет переданное сообщение через сокет. 

 

+listen(self) 

Цикл прослушивания сокета. Если принимает сообщение, отправляет его subscriber. 

 

 

 

---------------------------------------------- 

 

class Screen 

 

-self.game: Game 

 

+__init__(self, game) 

 

+open_(self) 

Экран становится открытым в Window Window. 

 

+keyboard_event(self, key) [abstract] 

 

 

---------------------------------------------- 

 

class Map: Screen 

хранит список всех объектов на карте. 

 

-self.game: Game 

-self.bases: [Base] 

-self.squads: [Squad] 

-self.turn: bool 

-self.moves_left: int 

 

 

+__init__(self, game) 

 

Вызывает self.open_() 

HostMap: 

Создаёт объекты на карте: базы, рандомно. Создаёт два Squad из одного солдата в двух разных концах карты, принадлежащих self.game.antagonist и self.game.protagonist соответственно. Рандомно выбирает, кто ходит первым.  

GuestMap: 

Запрашивает это все у сервера с помощью Network. 

 

+get_state(self) 

Возвращает словарь, где хранится вся информация о карте. 

 

+set_state(self, state) 

По словарю, приводит карту в соответствие с переданными данными. 

 

+send_state(self) 

Отправялет текущее состояние в сокет 

 

+keyboard_event(self, key) 

Смотрит - если сейчас ход протагониста - отдает ему соответствующие команды. Затем отсылает свое состояние в сокет. 

Иначе ничего не делает 

 

+network_event(self, message) 

Проводит на карте переданные с компьютера оппонента изменения 

 

+get_nearest(self, x, y) 

Находит близкие к данным координатам объекты на карте 

 

------------------------------------------------------ 

 

class Player 

 

-self.squads: [Squad]  

-self.game: Game 

-selected_squad: int 

 

+__init__(self, game) 

 

 

+add_squad(self, Squad) 

Добавляет переданный отряд в список отрядов игрока. 

 

+remove_squad(self, index) 

 

+select_squad(self, index) 

Делает переданный отряд выбранным 

 

+move(self, dx, dy) 

Пытается переместить выбранный отряд 

 

+interact(self) 

Ближайший отряд заимодействует с ближайшим объектом на карте. 

 

+select_another_squad(self) 

Выбирает другой отряд из списка отрядов. 

 

 

 

 

 

 

-------------------------------------- 

class Squad 

 

-self.x: int 

-self.y: int 

-self.master: Player 

-self.soldiers = [] 

 

+__init__(self, master) 

 

+move(self, dx, dy) 

Перемещает координаты 

 

+fight(self, other) 

Логика сражения отрядов. Кто то помирает. 

 

+invade_base(self, base) 

Логика захвата базы. 

 

+add_soldier(self, soldier) 

 

+remove_soldier(self, index) 

 

+die(self) 

Смерть и удаление себя из списка родителя. 

 

 

 

 

 

 

------------------------------------------- 

class Soldier 

 

-self.squad: Squad 

-self.armor: int 

-self.attack: int 

-self.hp: int 

 

+__init__(self, squad) 

 

+do_damage(self, damage) 

 

+die(self) 

 

 
--------------------------------------
 

Class Base 

 

-self.garisson: Squad 

-self.shop_soldiers = [(price, Soldier)] 

-self.master: Player 

-self.game: Game 

-self.x :int 

-self.y :int 

 

+__init__(self, game) 

 

+open_base_menu(self) 

 

+become_owned(self, player) 

 

 

-------------------------------------------

 

Class BaseMenu: Screen 

 

-self.selected_column: int 

-self.selected_row: int 

-self.base: Base 

 

+__init__(self, game, base) 

 

+keyboard_press(self, game) 

Логика перемещения по меню и покупок 