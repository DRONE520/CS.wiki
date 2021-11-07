# Gazebo Simulation (Сборка ПО симуляции БПЛА)
[Gazebo](http://gazebosim.org/)-это мощная среда 3D-моделирования для автономных роботов, которая подходит для тестирования избегания объектов и тестирования компьютерного зрения. Далее будем рассматривать его использование с SITL и одним транспортным средством.

**Поддерживаемые транспортные средства:** Quad (Iris and Solo, Hex (Typhoon H480), Generic quad delta VTOL, Tailsitter, Plane, Rover, Submarine/UUV.


[![Посмотреть на Youtube](https://s3-us-west-2.amazonaws.com/selbystorage/wp-content/uploads/2016/02/gazebo_quad_cam.png)](https://youtu.be/qfFF9-0k4KA)
![](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggTFI7XG4gIEdhemViby0tPlBsdWdpbjtcbiAgUGx1Z2luLS0-TUFWTGluaztcbiAgTUFWTGluay0tPlNJVEw7IiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)
### _Примечание_
> См. раздел [Симуляция (моделирование)](https://github.com/DRONE520/CS/wiki) для получения общей информации о симуляторах, среде моделирования и конфигурации моделирования (например, поддерживаемые транспортные средства).

## Установка
* macOS: [Development Environment on Mac](https://docs.px4.io/master/en/dev_setup/dev_env_mac.html)
* Linux: [Development Environment on Ubuntu LTS / Debian Linux > Gazebo, JMAVSim and NuttX (Pixhawk) Targets](https://docs.px4.io/master/en/dev_setup/dev_env_linux_ubuntu.html#gazebo-jmavsim-and-nuttx-pixhawk-targets)
* Windows: Not supported.

## Запуск моделирования

Запустите моделирование, запустив PX4 SITL и gazebo с конфигурацией планера для загрузки (multicopters, planes, VTOL, optical flow and multi-vehicle simulations are supported).

Самый простой способ сделать это - открыть терминал в корневом каталоге репозитория PX4 PX4-Автопилот и вызвать `make` для достижения желаемой цели. Например, для запуска моделирования квадрокоптера(по умолчанию):

`cd /path/to/PX4-Autopilot`

`make px4_sitl gazebo`


Поддерживаемые транспортные средства и make команды перечислены ниже (нажмите ссылки, чтобы просмотреть изображения транспортных средств).
| Транспортное средство  |     Команда             |
| ---------------------- | ----------------------- |
|[Quadrotor](https://docs.px4.io/master/en/simulation/gazebo_vehicles.html#quadrotor)| `make px4_sitl gazebo`  |
| [Quadrotor with Optical Flow](https://docs.px4.io/master/en/simulation/gazebo_vehicles.html#quadrotor_optical_flow)  | `make px4_sitl gazebo_iris_opt_flow`  |
|[3DR Solo (Quadrotor)](https://docs.px4.io/master/en/simulation/gazebo_vehicles.html#3dr_solo)| `make px4_sitl gazebo_solo`|
|[Typhoon H480 (Hexrotor)  (supports video streaming)](https://docs.px4.io/master/en/simulation/gazebo_vehicles.html#typhoon_h480)|`make px4_sitl gazebo_typhoon_h480`|
|[Standard Plane](https://docs.px4.io/master/en/simulation/gazebo_vehicles.html#standard_plane)|`make px4_sitl gazebo_plane`|
### _Примечание_
>Для получения полного списка целей сборки выполните команду make px4_sitl list_vmd_make_targets (и отфильтруйте те, которые начинаются с gazebo_).

Приведенные выше make-команды сначала создают PX4, а затем запускают его вместе с симулятором.

Как только PX4 запустится, он запустит оболочку PX4, как показано ниже.
![](https://sun9-76.userapi.com/impg/GHSMq_GaJjmQQmlYdYxAAOpdp6z3sfW6WR_ktA/TiB0ZapVHAQ.jpg?size=1016x686&quality=96&sign=7266cb79d7774b6aa2766a13dd4dd3d1&type=album)

Консоль выведет состояние, когда PX4 загрузит файлы инициализации и параметров для конкретного планера, дождется (и подключится) к симулятору. Как только появится информационная строка [ecl/EKF] `commencing GPS fusion`, транспортное средство готово к работе.

Вы можете поднять его в воздух, набрав: `pxh> commander takeoff`

С более подробной информацией о функциональных возможностях, предлагаемых Gazebo, можно ознакомиться [здесь](https://docs.px4.io/master/en/simulation/gazebo.html#usage-configuration-options).


## ROS
[ROS](https://www.ros.org/) (операционная система роботов) может использоваться с PX4 и симулятором Gazebo. Он использует узел [MAVROS](https://docs.px4.io/master/en/ros/mavros_installation.html) MAVLink для связи с PX4.

## Установка ROS и Gazebo
### _Примечание_
>ROS поддерживается только в Linux (не в macOS или Windows).

Самый простой способ настроить симуляцию PX4 с ROS в Ubuntu Linux - использовать стандартный сценарий установки, который можно найти [в среде разработки в Linux> Gazebo с ROS ](https://docs.px4.io/master/en/dev_setup/dev_env_linux_ubuntu.html#rosgazebo). Скрипт устанавливает все необходимое: PX4, ROS "Melodic", симулятор Gazebo 9 и [MAVROS](https://docs.px4.io/master/en/ros/mavros_installation.html).

### _Примечание_
>Скрипт следует стандартной инструкции по установке ROS "Melodic". (открывается в новом окне), в которую входит Gazebo 9.

## Запуск ROS / Simulation

Приведенную ниже команду можно использовать для запуска симуляции и подключения к ней ROS через MAVROS , где `fcu_url` это IP / порт компьютера, на котором выполняется симуляция:

`roslaunch mavros px4.launch fcu_url:="udp://:14540@192.168.1.36:14557"`

Чтобы подключиться к localhost, используйте этот URL:

`roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"`

## What's Happening Behind the Scenes

В этом разделе показано, как на самом деле работают ранее предоставленные инструкции по запуску (вы можете следовать им, чтобы вручную запустить моделирование и ROS).

Сначала запустите симулятор, используя следующую команду:

`no_sim=1 make px4_sitl_default gazebo`

Консоль будет выглядеть так:
![](https://sun9-21.userapi.com/impg/OPBOfw693KsxUUCw8ipe5kZWUJSuU6YpEdLTNQ/VN-YydKiUlc.jpg?size=1081x689&quality=96&sign=13e253680e81c7e4f1b5cf003d44ac4a&type=album)

## Способы расширения функциональности СПО симуляции БПЛА (добавление внешних факторов в симуляцию мира)
