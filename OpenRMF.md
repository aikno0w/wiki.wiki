#### Установка RMF:

```bash
sudo apt update && sudo apt install \
  python3-pip \
  curl \
  python3-colcon-mixin \
  ros-dev-tools \
  -y

sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget https://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -

python3 -m pip install flask-socketio fastapi uvicorn datamodel_code_generator

sudo rosdep init # run if first time using rosdep.
rosdep update

colcon mixin add default https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml
colcon mixin update default

sudo apt update && sudo apt install ros-humble-rmf-dev
```
#### Установка и настройка rmf_web:

```bash
curl -fsSL https://get.pnpm.io/install.sh | bash -
pnpm env use --global 20
pip3 install pipenv
sudo apt install python3-venv

cd ware_ws/src/rmf-web
pnpm install
```

##### Перезагрузите компьютер после выполнения вышеуказанных команд.
#### Обновление координат спавна из RMF и запуск множества роботов с Nav2 и RMF:

```bash
ros2 launch multi_robots_rmf_nav2 sim.launch.py 
ros2 launch rmf_sim warehouse_sim.launch.xml headless:=false
#### Отправка цели для RMF:

```bash
ros2 run rmf_demos_tasks dispatch_go_to_place -F v1 -R robot1 -p r1 --use_sim_time
```

    -F — имя флота.
    -R — имя робота.
    -p — конечная цель.

## Запуск RMF в веб-интерфейсе:
#### Запуск веб-интерфейса RMF:

```bash
cd ware_ws/src/rmf-web/packages/dashboard
pnpm start
```
#### Доступ к веб-интерфейсу:

#### Откройте браузер и перейдите по адресу: http://localhost:3000/robots

#### Примечание: Задача отправки целей через веб-интерфейс RMF в разработке, поэтому цели можно отправлять через ноду:

```bash
ros2 run rmf_demos_tasks dispatch_go_to_place -F v1 -R robot1 -p r1 --use_sim_time
```
Пример запуска Fleet Adapter + RViz:

docker run -it \
    --env="DISPLAY" \
    --env="QT_X11_NO_MITSHM=1" \
    --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
    --net=host \
    ware_sim /bin/bash -c -c "source /opt/ros/humble/setup.bash && source /ware_ws/install/local_setup.bash && export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/ware_ws/src/multi_robots_rmf_nav2/models && export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:/usr/local/lib/cmake/CycloneDDS && ros2 launch rmf_sim warehouse_sim.launch.xml headless:=false"
