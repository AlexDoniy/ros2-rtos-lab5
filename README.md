# Лабораторна робота №5 — Запуск

### 1. Збірка та запуск тестів
1. Перейдіть у каталог лабораторної роботи та запустіть контейнер:
   ```bash
   cd ~/lab5
   docker run -it --rm -v $(pwd)/lab5_gazebo_pkg:/ros2_ws/src/lab5_gazebo_pkg ros2_lab5_image
   ```

2. Усередині контейнера зберіть пакет, підключіть оточення та запустіть тест:
   ```bash
   colcon build --packages-select lab5_gazebo_pkg
   source /ros2_ws/install/setup.bash
   colcon test --packages-select lab5_gazebo_pkg --event-handlers console_direct+
   ```

### 2. Запуск симуляції та перевірка топіків
1. У поточній вкладці контейнера запустіть симуляцію в headless-режимі:
   ```bash
   ros2 launch lab5_gazebo_pkg gazebo_sim.launch.py gui:=false
   ```

2. Відкрийте друге вікно Ubuntu, підключіться до контейнера та перевірте топіки:
   ```bash
   docker exec -it $(docker ps -q -f ancestor=ros2_lab5_image) /entrypoint.sh bash
   ros2 topic list
   ros2 topic echo /odom --once
   ```
````[cite: 1]