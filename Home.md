Планируется создание игры-стратегии для 2 игроков, играющих по локальной сети, с простой 2D-графикой. Реализация будет происходить на языке программирования Python. Для поддержки графики будут использоваться библиотеки Gtk и Cairo, для работы с сетевым соединением - модуль socket. 

 

Суть игры - есть карта, на ней 12 баз, разбросанных случайно. Изначально у каждого игрока есть по 1 отряду, состоящему из единственного солдата. Игровой процесс состоит из ходов. За ход у каждого игрока есть 10 действий. Действием может быть перемещение на 1 клетку на карте, атака отряда противника, захват базы. Бои происходят автоматически, побеждает сильнейший отряд. Если база пуста, захват ее игроком происходит безболезненно для отряда. Иначе ему необходимо победить гарнизон базы. На базе можно купить в отряд новых солдат, разделить отряд на несколько. Игрок может переключаться между отрядами, это также отнимает одно действие. Каждый ход база, принадлежащая игроку, приносит деньги. Победа происходит, когда все базы принадлежат одному из игроков. 

 

Ниже приведен набросок ООП-архитектуры приложения. 

 

**class Game **

_-self.network: Network _

_-self.window: Window _

_-self.map: Map _

_-self.protagonist: Player _

_-self.antagonist: Player _

 

_+__init__(self) _

Первичная инициализация приложения. Создаёт объекты self.map, self.window, self.network отвечающие за карту, окно и сеть соответственно. Создаёт self.protagonist и self.antagonist. 

 

 

----------------------------------------- 

 

**class Graphics** – depends on the library 

 
-----------------------------------------
 

**class Window **

 

_-self.game: Game _

_-self.graphics: Graphics _

_-self.screen: Screen _

 

_+__init__(self, game) _

Выполняет инициализацию графической библиотеки, запуск основного цикла окна. 

 

_+set_current_screen(self, new_screen) _

Заменяет текущий экран (он получает сообщения и его отрисовывает окно) на переданного в качестве аргумента. 

 

_+draw(self) _

Функция рисования, которая знает, что и как рисовать. В зависимости от типа текущего экрана, рисует его необходимым образом. 

 

_+keyboard_press(self, key) _

Отправляет инфо о нажатии экрану. 

 

------------------------------------ 

 

**class Network **

 

_-self.game: Game _

_-self.subscriber: Map _

_-self.socket: socket.socket _

 

_+__init__ (self, game, subscriber) _

  Создаёт сокет необходимым образом. В отдельном потоке запускает listen для прослушивания сокета, ставит self.needs_to_listen = True. В качестве параметра конструктора передается subscriber. 

 

_+send(self, message) _

Отправляет переданное сообщение через сокет. 

 

_+listen(self) _

Цикл прослушивания сокета. Если принимает сообщение, отправляет его subscriber. 

 

 

 

---------------------------------------------- 

 

**class Screen **

 

_-self.game: Game _

 

_+__init__(self, game) _

 

_+open_(self) _

Экран становится открытым в Window Window. 

 

_+keyboard_event(self, key) [abstract] _

 

 

---------------------------------------------- 

 

**class Map: Screen **

хранит список всех объектов на карте. 

 

_-self.game: Game _

_-self.bases: [Base] _

_-self.squads: [Squad] _

_-self.turn: bool _

_-self.moves_left: int _

 

 

_+__init__(self, game) _

 

Вызывает self.open_() 

HostMap: 

Создаёт объекты на карте: базы, рандомно. Создаёт два Squad из одного солдата в двух разных концах карты, принадлежащих self.game.antagonist и self.game.protagonist соответственно. Рандомно выбирает, кто ходит первым.  

GuestMap: 

Запрашивает это все у сервера с помощью Network. 

 

_+get_state(self) _

Возвращает словарь, где хранится вся информация о карте. 

 

_+set_state(self, state) _

По словарю, приводит карту в соответствие с переданными данными. 

 

_+send_state(self) _

Отправялет текущее состояние в сокет 

 

_+keyboard_event(self, key) _

Смотрит - если сейчас ход протагониста - отдает ему соответствующие команды. Затем отсылает свое состояние в сокет. 

Иначе ничего не делает 

 

_+network_event(self, message) _

Проводит на карте переданные с компьютера оппонента изменения 

 

_+get_nearest(self, x, y) _

Находит близкие к данным координатам объекты на карте 

 

------------------------------------------------------ 

 

**class Player **

 

_-self.squads: [Squad]  _

_-self.game: Game _

_-selected_squad: int _

 

_+__init__(self, game) _

 

 

_+add_squad(self, Squad)_ 

Добавляет переданный отряд в список отрядов игрока. 

 

_+remove_squad(self, index) _

 

_+select_squad(self, index) _

Делает переданный отряд выбранным 

 

_+move(self, dx, dy) _

Пытается переместить выбранный отряд 

 

_+interact(self) _

Ближайший отряд заимодействует с ближайшим объектом на карте. 

 

_+select_another_squad(self) _

Выбирает другой отряд из списка отрядов. 

 

 

 

 

 

 

-------------------------------------- 

**class Squad **

 

_-self.x: int _

_-self.y: int _

_-self.master: Player _

_-self.soldiers = [] _

 

_+__init__(self, master) _

 

_+move(self, dx, dy) _

Перемещает координаты 

 

_+fight(self, other) _

Логика сражения отрядов. Кто то помирает. 

 

_+invade_base(self, base) _

Логика захвата базы. 

 

_+add_soldier(self, soldier) _

 

_+remove_soldier(self, index) _

 

_+die(self) _

Смерть и удаление себя из списка родителя. 

 

 

 

 

 

 

------------------------------------------- 

**class Soldier **

 

_-self.squad: Squad _

_-self.armor: int_ 

_-self.attack: int _

_-self.hp: int _

 

_+__init__(self, squad) _

 

_+do_damage(self, damage) _

 

_+die(self) _

 

 
--------------------------------------
 

**Class Base **

 

_-self.garisson: Squad _

_-self.shop_soldiers = [(price, Soldier)] _

_-self.master: Player _

_-self.game: Game _

_-self.x :int _

_-self.y :int _

 

_+__init__(self, game) _

 

_+open_base_menu(self) _

 

_+become_owned(self, player)_ 

 

 

-------------------------------------------

 

**Class BaseMenu: Screen **

 

_-self.selected_column: int _

_-self.selected_row: int _

_-self.base: Base _

 

_+__init__(self, game, base) _

 

_+keyboard_press(self, game) _

Логика перемещения по меню и покупок 