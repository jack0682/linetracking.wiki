# TurtleBot3 LineTracking 워크스페이스 - Launch File 연결 구조 문서화

> **버전:** 1.0.0  
> **최종 업데이트:** 2025-08-25  
> **워크스페이스 경로:** `/Users/ojaehong/turtlebot3_ws/linetracking`  
> **ROS 배포판:** ROS 2 (Humble/Iron 호환)

## 목차
1. [Launch File 개요](#launch-file-개요)
2. [하드웨어 Launch File](#하드웨어-launch-file)
3. [SLAM 및 네비게이션 Launch File](#slam-및-네비게이션-launch-file)
4. [Autorace Launch File](#autorace-launch-file)
5. [시뮬레이션 Launch File](#시뮬레이션-launch-file)
6. [Launch File 의존성 구조](#launch-file-의존성-구조)
7. [Launch File 사용 가이드](#launch-file-사용-가이드)
8. [커스텀 Launch File 작성 방법](#커스텀-launch-file-작성-방법)

---

## Launch File 개요

TurtleBot3 LineTracking 워크스페이스는 총 **33개의 Launch File**을 포함하여 다양한 기능과 시나리오를 지원합니다. 이러한 런치 파일들은 체계적으로 분류되어 있으며, 각각 특정한 목적과 역할을 담당합니다.

### Launch File 분류

| 분류 | 파일 수 | 주요 기능 | 위치 |
|------|---------|-----------|------|
| **하드웨어 런치** | 4개 | 실제 로봇 하드웨어 제어 | `turtlebot3_bringup/launch/` |
| **SLAM/네비게이션** | 3개 | 매핑 및 자율 네비게이션 | `cartographer/`, `navigation2/` |
| **자율주행 레이싱** | 7개 | 라인 추종 및 미션 수행 | `autorace_*/launch/` |
| **시뮬레이션** | 19개 | Gazebo 시뮬레이션 환경 | `*_gazebo/launch/` |

### Launch File 실행 순서

```mermaid
graph TD
    A[환경 설정] --> B[로봇 모델 선택]
    B --> C[하드웨어 또는 시뮬레이션 선택]
    
    C --> D[실제 하드웨어]
    C --> E[시뮬레이션]
    
    D --> F[robot.launch.py]
    E --> G[gazebo_world.launch.py]
    
    F --> H[기능 선택]
    G --> H
    
    H --> I[SLAM/매핑]
    H --> J[네비게이션]
    H --> K[자율주행 레이싱]
    
    I --> L[cartographer.launch.py]
    J --> M[navigation2.launch.py]
    K --> N[detect_*.launch.py]
```

---

## 하드웨어 Launch File

실제 TurtleBot3 하드웨어를 제어하고 관리하는 기본 런치 파일들입니다.

### 2.1 `robot.launch.py` - 메인 로봇 런치

**파일 위치:** `src/turtlebot3/turtlebot3_bringup/launch/robot.launch.py`  
**목적:** TurtleBot3 하드웨어의 기본 시스템을 초기화하고 핵심 노드들을 실행합니다.

#### Launch 구조 분석

```python
#!/usr/bin/env python3

import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node

def generate_launch_description():
    # 환경 변수에서 로봇 모델 가져오기
    turtlebot3_model = os.environ.get('TURTLEBOT3_MODEL', 'burger')
    
    # 패키지 경로 설정
    bringup_dir = get_package_share_directory('turtlebot3_bringup')
    description_dir = get_package_share_directory('turtlebot3_description')
    
    # Launch 인수 정의
    declare_model_arg = DeclareLaunchArgument(
        'model',
        default_value=turtlebot3_model,
        description='TurtleBot3 model: burger, waffle, waffle_pi'
    )
    
    declare_usb_port_arg = DeclareLaunchArgument(
        'usb_port',
        default_value='/dev/ttyACM0',
        description='USB port for OpenCR communication'
    )
    
    # 파라미터 파일 경로 설정
    param_file = os.path.join(
        bringup_dir,
        'param',
        LaunchConfiguration('model') + '.yaml'
    )
    
    # 메인 TurtleBot3 노드 실행
    turtlebot3_node = Node(
        package='turtlebot3_node',
        executable='turtlebot3_ros',
        name='turtlebot3_node',
        output='screen',
        parameters=[param_file],
        arguments=[LaunchConfiguration('usb_port')],
        emulate_tty=True
    )
    
    # 로봇 상태 발행자 실행
    robot_state_publisher_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            description_dir, 
            '/launch/turtlebot3_state_publisher.launch.py'
        ]),
        launch_arguments={'model': LaunchConfiguration('model')}.items(),
    )
    
    return LaunchDescription([
        declare_model_arg,
        declare_usb_port_arg,
        turtlebot3_node,
        robot_state_publisher_cmd,
    ])
```

#### Launch 파라미터

| 파라미터 | 기본값 | 설명 | 가능한 값 |
|----------|--------|------|-----------|
| `model` | `burger` | TurtleBot3 모델 선택 | `burger`, `waffle`, `waffle_pi` |
| `usb_port` | `/dev/ttyACM0` | OpenCR 통신 포트 | USB 장치 경로 |

#### 실행되는 노드

1. **turtlebot3_node**: 메인 하드웨어 인터페이스
   - 모터 제어 및 센서 데이터 수집
   - Dynamixel SDK를 통한 하드웨어 통신
   - 오도메트리 및 IMU 데이터 발행

2. **robot_state_publisher**: 로봇 모델 상태 발행
   - URDF 기반 로봇 모델 정보 제공
   - TF 트리 관리 및 발행

#### 사용 예시

```bash
# 기본 실행 (환경 변수 사용)
export TURTLEBOT3_MODEL=waffle_pi
ros2 launch turtlebot3_bringup robot.launch.py

# 파라미터 직접 지정
ros2 launch turtlebot3_bringup robot.launch.py model:=burger usb_port:=/dev/ttyUSB0

# 네임스페이스 적용
ros2 launch turtlebot3_bringup robot.launch.py model:=waffle namespace:=tb3_1
```

### 2.2 `camera.launch.py` - 카메라 노드 런치

**파일 위치:** `src/turtlebot3/turtlebot3_bringup/launch/camera.launch.py`  
**목적:** TurtleBot3 Waffle Pi의 카메라 시스템을 초기화하고 관련 노드들을 실행합니다.

#### Launch 구조

```python
def generate_launch_description():
    # 카메라 타입 선택 (USB 또는 RPi 카메라)
    declare_camera_type_arg = DeclareLaunchArgument(
        'camera_type',
        default_value='usb_cam',
        description='Camera type: usb_cam, raspicam'
    )
    
    # 카메라 노드 설정
    camera_node = Node(
        package='usb_cam',
        executable='usb_cam_node_exe',
        name='camera',
        namespace='camera',
        output='screen',
        parameters=[{
            'video_device': '/dev/video0',
            'image_width': 640,
            'image_height': 480,
            'pixel_format': 'yuyv',
            'framerate': 30.0,
            'camera_name': 'turtlebot3_camera',
            'camera_info_url': 'package://turtlebot3_bringup/camera_info/turtlebot3_waffle_pi_camera.yaml'
        }]
    )
    
    # 이미지 변환 노드
    image_transport_node = Node(
        package='image_transport',
        executable='republish',
        name='image_republisher',
        arguments=['raw', 'compressed'],
        remappings=[
            ('in', '/camera/image_raw'),
            ('out/compressed', '/camera/image_raw/compressed')
        ]
    )
    
    return LaunchDescription([
        declare_camera_type_arg,
        camera_node,
        image_transport_node,
    ])
```

#### 카메라 설정 파라미터

```yaml
# 카메라 파라미터 예시
camera_parameters:
  video_device: '/dev/video0'     # 비디오 장치 경로
  image_width: 640                # 이미지 너비
  image_height: 480               # 이미지 높이
  pixel_format: 'yuyv'            # 픽셀 포맷
  framerate: 30.0                 # 프레임레이트
  brightness: 0                   # 밝기 (-64 ~ 64)
  contrast: 32                    # 대비 (0 ~ 64)
  saturation: 32                  # 채도 (0 ~ 128)
  sharpness: 24                   # 샤프니스 (0 ~ 255)
  auto_focus: false               # 자동 포커스
  focus: 0                        # 포커스 (0 ~ 255)
```

### 2.3 `turtlebot3_state_publisher.launch.py` - 상태 퍼블리셔

**파일 위치:** `src/turtlebot3/turtlebot3_bringup/launch/turtlebot3_state_publisher.launch.py`  
**목적:** 로봇의 URDF 모델을 로드하고 변환 정보를 발행합니다.

#### Launch 구조

```python
def generate_launch_description():
    # URDF 파일 경로 설정
    urdf_file_name = LaunchConfiguration('model') + '.urdf'
    urdf_path = os.path.join(
        get_package_share_directory('turtlebot3_description'),
        'urdf',
        urdf_file_name
    )
    
    # URDF 파일 읽기
    with open(urdf_path, 'r') as infp:
        robot_desc = infp.read()
    
    # Robot State Publisher 노드
    robot_state_publisher_node = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        name='robot_state_publisher',
        output='screen',
        parameters=[{
            'robot_description': robot_desc,
            'use_sim_time': False,
            'publish_frequency': 50.0
        }],
        emulate_tty=True,
    )
    
    # Joint State Publisher (선택적)
    joint_state_publisher_node = Node(
        package='joint_state_publisher',
        executable='joint_state_publisher',
        name='joint_state_publisher',
        condition=IfCondition(LaunchConfiguration('use_joint_state_publisher'))
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('model', default_value='burger'),
        DeclareLaunchArgument('use_joint_state_publisher', default_value='false'),
        robot_state_publisher_node,
        joint_state_publisher_node,
    ])
```

### 2.4 `rviz2.launch.py` - 시각화 런치

**파일 위치:** `src/turtlebot3/turtlebot3_bringup/launch/rviz2.launch.py`  
**목적:** RViz2를 실행하여 로봇 상태와 센서 데이터를 시각화합니다.

#### Launch 구조

```python
def generate_launch_description():
    # RViz 설정 파일 경로
    rviz_config_file = LaunchConfiguration('rviz_config_file')
    rviz_config_path = os.path.join(
        get_package_share_directory('turtlebot3_bringup'),
        'rviz',
        rviz_config_file
    )
    
    # RViz2 노드 실행
    rviz_node = Node(
        package='rviz2',
        executable='rviz2',
        name='rviz2',
        arguments=['-d', rviz_config_path],
        output='screen',
        emulate_tty=True,
    )
    
    return LaunchDescription([
        DeclareLaunchArgument(
            'rviz_config_file',
            default_value='turtlebot3_model.rviz',
            description='RViz config file name'
        ),
        rviz_node,
    ])
```

---

## SLAM 및 네비게이션 Launch File

자율 네비게이션과 매핑을 위한 런치 파일들입니다.

### 3.1 `cartographer.launch.py` - SLAM 매핑

**파일 위치:** `src/turtlebot3/turtlebot3_cartographer/launch/cartographer.launch.py`  
**목적:** Google Cartographer를 사용하여 실시간 SLAM 매핑을 수행합니다.

#### Launch 구조

```python
def generate_launch_description():
    # Cartographer 설정 파일 경로
    cartographer_config_dir = os.path.join(
        get_package_share_directory('turtlebot3_cartographer'),
        'config'
    )
    configuration_basename = LaunchConfiguration('configuration_basename')
    
    # Cartographer 노드 실행
    cartographer_node = Node(
        package='cartographer_ros',
        executable='cartographer_node',
        name='cartographer_node',
        output='screen',
        parameters=[{
            'use_sim_time': LaunchConfiguration('use_sim_time')
        }],
        arguments=[
            '-configuration_directory', cartographer_config_dir,
            '-configuration_basename', configuration_basename,
        ],
    )
    
    # 점유 그리드 발행자
    occupancy_grid_node = Node(
        package='cartographer_ros',
        executable='cartographer_occupancy_grid_node',
        name='occupancy_grid_node',
        output='screen',
        parameters=[{
            'use_sim_time': LaunchConfiguration('use_sim_time')
        }],
        arguments=['-resolution', '0.05'],
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        DeclareLaunchArgument('configuration_basename', default_value='turtlebot3_lds_2d.lua'),
        cartographer_node,
        occupancy_grid_node,
    ])
```

#### Cartographer 설정 파라미터

```lua
-- turtlebot3_lds_2d.lua 주요 설정
include "map_builder.lua"
include "trajectory_builder.lua"

options = {
  map_builder = MAP_BUILDER,
  trajectory_builder = TRAJECTORY_BUILDER,
  
  -- 프레임 설정
  map_frame = "map",
  tracking_frame = "base_footprint",
  published_frame = "base_footprint",
  odom_frame = "odom",
  
  -- 센서 설정
  num_laser_scans = 1,              -- LiDAR 스캔 수
  num_point_clouds = 0,             -- 포인트 클라우드 수
  
  -- 발행 주기
  submap_publish_period_sec = 0.3,   -- 서브맵 발행 주기
  pose_publish_period_sec = 5e-3,    -- 포즈 발행 주기
  trajectory_publish_period_sec = 30e-3,  -- 궤적 발행 주기
  
  -- 타임아웃 설정
  lookup_transform_timeout_sec = 0.2,
}

-- 2D SLAM 최적화
TRAJECTORY_BUILDER_2D.use_imu_data = false
TRAJECTORY_BUILDER_2D.min_range = 0.12
TRAJECTORY_BUILDER_2D.max_range = 3.5
TRAJECTORY_BUILDER_2D.missing_data_ray_length = 3.0
```

#### 실행 및 사용법

```bash
# 기본 SLAM 시작
ros2 launch turtlebot3_cartographer cartographer.launch.py

# 시뮬레이션에서 실행
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=true

# 맵 저장
ros2 run nav2_map_server map_saver_cli -f my_map
```

### 3.2 `occupancy_grid.launch.py` - 점유 그리드 생성

**파일 위치:** `src/turtlebot3/turtlebot3_cartographer/launch/occupancy_grid.launch.py`  
**목적:** Cartographer의 출력을 점유 그리드 맵으로 변환합니다.

#### Launch 구조

```python
def generate_launch_description():
    # 점유 그리드 노드 설정
    occupancy_grid_node = Node(
        package='cartographer_ros',
        executable='cartographer_occupancy_grid_node',
        name='occupancy_grid_node',
        output='screen',
        parameters=[{
            'use_sim_time': LaunchConfiguration('use_sim_time'),
            'resolution': LaunchConfiguration('resolution'),
            'publish_period_sec': 1.0,
        }],
        arguments=[
            '-resolution', LaunchConfiguration('resolution'),
            '-publish_period_sec', '1.0'
        ],
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        DeclareLaunchArgument('resolution', default_value='0.05'),
        occupancy_grid_node,
    ])
```

### 3.3 `navigation2.launch.py` - 자율 네비게이션

**파일 위치:** `src/turtlebot3/turtlebot3_navigation2/launch/navigation2.launch.py`  
**목적:** Navigation2 스택을 실행하여 자율 네비게이션을 수행합니다.

#### Launch 구조

```python
def generate_launch_description():
    # 네비게이션 설정 디렉토리
    nav2_bringup_dir = get_package_share_directory('nav2_bringup')
    turtlebot3_navigation2_dir = get_package_share_directory('turtlebot3_navigation2')
    
    # 파라미터 파일 경로
    nav2_params_file = LaunchConfiguration('params_file')
    default_nav2_params_file = os.path.join(
        turtlebot3_navigation2_dir,
        'param',
        LaunchConfiguration('model') + '.yaml'
    )
    
    # 맵 파일 경로
    map_file = LaunchConfiguration('map')
    default_map_file = os.path.join(
        turtlebot3_navigation2_dir,
        'map',
        'map.yaml'
    )
    
    # Navigation2 런치 포함
    nav2_launch_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(nav2_bringup_dir, 'launch', 'bringup_launch.py')
        ),
        launch_arguments={
            'map': map_file,
            'params_file': nav2_params_file,
            'use_sim_time': LaunchConfiguration('use_sim_time'),
            'autostart': LaunchConfiguration('autostart'),
        }.items(),
    )
    
    # RViz 실행
    rviz_config_file = os.path.join(
        turtlebot3_navigation2_dir,
        'rviz',
        'tb3_navigation2.rviz'
    )
    
    rviz_cmd = Node(
        package='rviz2',
        executable='rviz2',
        name='rviz2',
        arguments=['-d', rviz_config_file],
        parameters=[{'use_sim_time': LaunchConfiguration('use_sim_time')}],
        output='screen'
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('model', default_value='burger'),
        DeclareLaunchArgument('map', default_value=default_map_file),
        DeclareLaunchArgument('params_file', default_value=default_nav2_params_file),
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        DeclareLaunchArgument('autostart', default_value='true'),
        DeclareLaunchArgument('use_rviz', default_value='true'),
        
        nav2_launch_cmd,
        rviz_cmd,
    ])
```

#### Navigation2 컴포넌트

실행되는 주요 노드들:

1. **Map Server**: 맵 파일 로드 및 서비스
2. **AMCL**: 적응형 몬테카를로 위치추정
3. **Planner Server**: 전역 경로 계획
4. **Controller Server**: 지역 경로 추종
5. **Recoveries Server**: 복구 동작 관리
6. **BT Navigator**: 행동 트리 기반 네비게이션 로직
7. **Lifecycle Manager**: 노드 생명주기 관리

#### 실행 예시

```bash
# 기본 네비게이션 실행
ros2 launch turtlebot3_navigation2 navigation2.launch.py

# 커스텀 맵으로 실행
ros2 launch turtlebot3_navigation2 navigation2.launch.py map:=/path/to/my_map.yaml

# Waffle Pi 모델로 실행
ros2 launch turtlebot3_navigation2 navigation2.launch.py model:=waffle_pi
```

---

## Autorace Launch File

자율주행 레이싱 기능을 위한 런치 파일들입니다.

### 4.1 감지 모듈 Launch Files

#### 4.1.1 `detect_lane.launch.py` - 차선 감지

**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_detect/launch/detect_lane.launch.py`  
**목적:** 컴퓨터 비전을 사용한 차선 감지 알고리즘을 실행합니다.

```python
def generate_launch_description():
    # 차선 감지 노드
    detect_lane_node = Node(
        package='turtlebot3_autorace_detect',
        executable='detect_lane',
        name='detect_lane',
        output='screen',
        parameters=[{
            'use_sim_time': LaunchConfiguration('use_sim_time'),
            'debug': LaunchConfiguration('debug'),
            'calibration_mode': LaunchConfiguration('calibration_mode'),
        }],
        remappings=[
            ('/camera/image_raw', '/camera/image_raw'),
            ('/detect/lane', '/detect/lane'),
        ]
    )
    
    # 이미지 보정 노드
    image_compensation_node = Node(
        package='turtlebot3_autorace_camera',
        executable='image_compensation',
        name='image_compensation',
        output='screen',
        parameters=[compensation_params],
        remappings=[
            ('/camera/image_raw', '/camera/image_raw/original'),
            ('/camera/image_compensated', '/camera/image_raw'),
        ]
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        DeclareLaunchArgument('debug', default_value='false'),
        DeclareLaunchArgument('calibration_mode', default_value='false'),
        
        image_compensation_node,
        detect_lane_node,
    ])
```

#### 4.1.2 `detect_traffic_light.launch.py` - 신호등 감지

**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_detect/launch/detect_traffic_light.launch.py`

```python
def generate_launch_description():
    # 파라미터 파일 로드
    traffic_light_params = os.path.join(
        get_package_share_directory('turtlebot3_autorace_detect'),
        'param', 'traffic_light', 'traffic_light.yaml'
    )
    
    # 신호등 감지 노드
    detect_traffic_light_node = Node(
        package='turtlebot3_autorace_detect',
        executable='detect_traffic_light',
        name='detect_traffic_light',
        output='screen',
        parameters=[traffic_light_params],
        remappings=[
            ('/camera/image_raw', '/camera/image_raw'),
            ('/detect/traffic_light', '/detect/traffic_light'),
        ]
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        detect_traffic_light_node,
    ])
```

#### 4.1.3 `detect_sign.launch.py` - 교통 표지판 감지

```python
def generate_launch_description():
    # 표지판 감지 노드들
    sign_detection_nodes = []
    
    sign_types = ['construction', 'intersection', 'left', 'parking', 'right', 'stop', 'tunnel']
    
    for sign_type in sign_types:
        node = Node(
            package='turtlebot3_autorace_detect',
            executable=f'detect_{sign_type}_sign',
            name=f'detect_{sign_type}_sign',
            output='screen',
            parameters=[{
                'template_path': f'package://turtlebot3_autorace_detect/image/{sign_type}.png',
                'threshold': 0.7,
                'use_sim_time': LaunchConfiguration('use_sim_time'),
            }],
            remappings=[
                ('/camera/image_raw', '/camera/image_raw'),
                ('/detect/sign', f'/detect/{sign_type}_sign'),
            ]
        )
        sign_detection_nodes.append(node)
    
    # 표지판 융합 노드
    sign_fusion_node = Node(
        package='turtlebot3_autorace_detect',
        executable='sign_fusion',
        name='sign_fusion',
        output='screen',
        parameters=[{
            'confidence_threshold': 0.8,
            'temporal_window': 5,
        }]
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        *sign_detection_nodes,
        sign_fusion_node,
    ])
```

#### 4.1.4 `detect_level_crossing.launch.py` - 건널목 감지

```python
def generate_launch_description():
    # 건널목 감지 파라미터
    level_crossing_params = os.path.join(
        get_package_share_directory('turtlebot3_autorace_detect'),
        'param', 'level', 'level.yaml'
    )
    
    # 건널목 감지 노드
    detect_level_crossing_node = Node(
        package='turtlebot3_autorace_detect',
        executable='detect_level_crossing',
        name='detect_level_crossing',
        output='screen',
        parameters=[level_crossing_params],
        remappings=[
            ('/camera/image_raw', '/camera/image_raw'),
            ('/detect/level_crossing', '/detect/level_crossing'),
        ]
    )
    
    # 건널목 상태 모니터
    level_crossing_monitor_node = Node(
        package='turtlebot3_autorace_detect',
        executable='level_crossing_monitor',
        name='level_crossing_monitor',
        output='screen',
        parameters=[{
            'safety_distance': 0.5,      # 안전 거리 (m)
            'wait_time': 3.0,            # 대기 시간 (초)
        }]
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        detect_level_crossing_node,
        level_crossing_monitor_node,
    ])
```

### 4.2 미션 실행 Launch Files

#### 4.2.1 `control_lane.launch.py` - 라인 추종 제어

**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_mission/launch/control_lane.launch.py`

```python
def generate_launch_description():
    # 라인 추종 컨트롤러 노드
    control_lane_node = Node(
        package='turtlebot3_autorace_mission',
        executable='control_lane',
        name='control_lane',
        output='screen',
        parameters=[{
            # PID 컨트롤러 파라미터
            'kp': 0.8,
            'ki': 0.0,
            'kd': 0.3,
            
            # 속도 제어 파라미터
            'base_speed': 0.1,
            'max_speed': 0.22,
            'min_speed': 0.05,
            
            # 안전 파라미터
            'lane_departure_threshold': 50,
            'emergency_stop_distance': 30,
            
            'use_sim_time': LaunchConfiguration('use_sim_time'),
        }],
        remappings=[
            ('/detect/lane', '/detect/lane'),
            ('/cmd_vel', '/cmd_vel'),
        ]
    )
    
    # 차선 감지 런치 포함
    detect_lane_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_autorace_detect'),
            '/launch/detect_lane.launch.py'
        ]),
        launch_arguments={
            'use_sim_time': LaunchConfiguration('use_sim_time'),
            'debug': 'false',
        }.items()
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        DeclareLaunchArgument('debug', default_value='false'),
        
        detect_lane_launch,
        control_lane_node,
    ])
```

#### 4.2.2 `mission_construction.launch.py` - 공사 구간 미션

```python
def generate_launch_description():
    # 공사 구간 회피 노드
    avoid_construction_node = Node(
        package='turtlebot3_autorace_mission',
        executable='avoid_construction',
        name='avoid_construction',
        output='screen',
        parameters=[{
            'avoidance_distance': 0.8,    # 회피 거리 (m)
            'avoidance_speed': 0.1,       # 회피 속도 (m/s)
            'return_distance': 1.5,       # 복귀 거리 (m)
            'safety_margin': 0.3,         # 안전 마진 (m)
        }],
        remappings=[
            ('/detect/construction_sign', '/detect/construction_sign'),
            ('/scan', '/scan'),
            ('/cmd_vel', '/cmd_vel'),
        ]
    )
    
    # 공사 표지판 감지 런치 포함
    detect_construction_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_autorace_detect'),
            '/launch/detect_sign.launch.py'
        ])
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        
        detect_construction_launch,
        avoid_construction_node,
    ])
```

#### 4.2.3 `mission_tunnel.launch.py` - 터널 통과 미션

```python
def generate_launch_description():
    # 터널 통과 제어 노드
    mission_tunnel_node = Node(
        package='turtlebot3_autorace_mission',
        executable='mission_tunnel',
        name='mission_tunnel',
        output='screen',
        parameters=[{
            'tunnel_speed': 0.15,         # 터널 내 속도 (m/s)
            'approach_distance': 1.0,     # 접근 거리 (m)
            'exit_distance': 1.2,         # 출구 거리 (m)
            'light_threshold': 100,       # 조도 임계값
        }],
        remappings=[
            ('/detect/tunnel_sign', '/detect/tunnel_sign'),
            ('/sensor_state', '/sensor_state'),
            ('/cmd_vel', '/cmd_vel'),
        ]
    )
    
    # 터널 표지판 감지
    detect_tunnel_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_autorace_detect'),
            '/launch/detect_sign.launch.py'
        ])
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        
        detect_tunnel_launch,
        mission_tunnel_node,
    ])
```

### 4.3 통합 자율주행 Launch File

#### `autorace_complete.launch.py` - 완전 자율주행

```python
def generate_launch_description():
    # 모든 감지 모듈 실행
    detection_launches = [
        'detect_lane.launch.py',
        'detect_traffic_light.launch.py', 
        'detect_sign.launch.py',
        'detect_level_crossing.launch.py',
    ]
    
    detection_launch_cmds = []
    for launch_file in detection_launches:
        cmd = IncludeLaunchDescription(
            PythonLaunchDescriptionSource([
                get_package_share_directory('turtlebot3_autorace_detect'),
                f'/launch/{launch_file}'
            ]),
            launch_arguments={'use_sim_time': LaunchConfiguration('use_sim_time')}.items()
        )
        detection_launch_cmds.append(cmd)
    
    # 미션 노드들 실행
    mission_nodes = [
        Node(
            package='turtlebot3_autorace_core',
            executable='core_node_controller',
            name='core_node_controller',
            output='screen',
            parameters=[{
                'use_sim_time': LaunchConfiguration('use_sim_time'),
                'mode_control': True,
            }]
        ),
        Node(
            package='turtlebot3_autorace_mission',
            executable='mission_parking',
            name='mission_parking', 
            output='screen'
        ),
        Node(
            package='turtlebot3_autorace_mission',
            executable='mission_level_crossing',
            name='mission_level_crossing',
            output='screen'
        ),
        Node(
            package='turtlebot3_autorace_mission',
            executable='avoid_construction',
            name='avoid_construction',
            output='screen'
        ),
        Node(
            package='turtlebot3_autorace_mission',
            executable='mission_tunnel',
            name='mission_tunnel',
            output='screen'
        ),
    ]
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false'),
        
        # 모든 감지 모듈
        *detection_launch_cmds,
        
        # 모든 미션 노드
        *mission_nodes,
    ])
```

---

## 5. Simulation Launch Files (시뮬레이션 런치 파일)

### 5.1 기본 시뮬레이션 환경

#### 5.1.1 `empty_world.launch.py` - 빈 월드

```python
def generate_launch_description():
    # Gazebo 월드 파일 설정
    world_file = os.path.join(
        get_package_share_directory('turtlebot3_gazebo'),
        'worlds',
        'empty_world.world'
    )
    
    # Gazebo 서버 실행
    gazebo_server = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('gazebo_ros'),
            '/launch/gzserver.launch.py'
        ]),
        launch_arguments={
            'world': world_file,
            'pause': 'false',
            'verbose': 'true'
        }.items()
    )
    
    # Gazebo 클라이언트 (GUI) 실행
    gazebo_client = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('gazebo_ros'),
            '/launch/gzclient.launch.py'
        ])
    )
    
    # TurtleBot3 로봇 상태 퍼블리셔
    robot_state_publisher = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_bringup'),
            '/launch/turtlebot3_state_publisher.launch.py'
        ]),
        launch_arguments={
            'use_sim_time': 'true',
        }.items()
    )
    
    # TurtleBot3 스폰
    spawn_entity = Node(
        package='gazebo_ros',
        executable='spawn_entity.py',
        arguments=[
            '-entity', 'turtlebot3_waffle_pi',
            '-topic', '/robot_description',
            '-x', '0.0',
            '-y', '0.0', 
            '-z', '0.1'
        ],
        output='screen'
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='true'),
        
        gazebo_server,
        gazebo_client,
        robot_state_publisher,
        spawn_entity,
    ])
```

#### 5.1.2 `turtlebot3_world.launch.py` - TurtleBot3 월드

```python
def generate_launch_description():
    # TurtleBot3 전용 월드 파일
    world_file = os.path.join(
        get_package_share_directory('turtlebot3_gazebo'),
        'worlds',
        'turtlebot3_world.world'
    )
    
    # 물리 엔진 설정
    physics_params = {
        'max_step_size': '0.001',
        'real_time_factor': '1.0',
        'real_time_update_rate': '1000',
    }
    
    # Gazebo 서버
    gazebo_server = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('gazebo_ros'),
            '/launch/gzserver.launch.py'
        ]),
        launch_arguments={
            'world': world_file,
            'verbose': 'true',
            'physics': 'ode',
            **physics_params
        }.items()
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('robot_model', default_value='waffle_pi'),
        DeclareLaunchArgument('x_pose', default_value='0.0'),
        DeclareLaunchArgument('y_pose', default_value='0.0'),
        DeclareLaunchArgument('z_pose', default_value='0.01'),
        
        gazebo_server,
        # 추가 구성요소들...
    ])
```

### 5.2 자율주행 시뮬레이션

#### 5.2.1 `autorace_stage_1.launch.py` - 1단계 트랙

```python
def generate_launch_description():
    # 1단계 자율주행 트랙 월드
    world_file = os.path.join(
        get_package_share_directory('turtlebot3_gazebo'),
        'worlds',
        'turtlebot3_autorace_stage_1.world'
    )
    
    # 카메라 설정
    camera_params = {
        'camera_calibration_mode': False,
        'image_topic': '/camera/image',
        'camera_info_topic': '/camera/camera_info',
    }
    
    # 자율주행 감지 노드들
    autorace_nodes = [
        Node(
            package='turtlebot3_autorace_detect',
            executable='detect_lane',
            name='detect_lane',
            parameters=[camera_params],
            remappings=[('/detect/lane', '/detect/lane')]
        ),
        Node(
            package='turtlebot3_autorace_detect', 
            executable='detect_traffic_light',
            name='detect_traffic_light',
            parameters=[camera_params]
        ),
    ]
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='true'),
        
        # Gazebo 환경
        IncludeLaunchDescription(
            PythonLaunchDescriptionSource([
                get_package_share_directory('gazebo_ros'),
                '/launch/gazebo.launch.py'
            ]),
            launch_arguments={'world': world_file}.items()
        ),
        
        # 로봇 모델
        IncludeLaunchDescription(
            PythonLaunchDescriptionSource([
                get_package_share_directory('turtlebot3_bringup'),
                '/launch/turtlebot3_state_publisher.launch.py'
            ]),
            launch_arguments={'use_sim_time': 'true'}.items()
        ),
        
        # 자율주행 노드들
        *autorace_nodes,
    ])
```

#### 5.2.2 `autorace_stage_2.launch.py` - 2단계 트랙 (완전 코스)

```python
def generate_launch_description():
    # 2단계 완전 자율주행 코스
    world_file = os.path.join(
        get_package_share_directory('turtlebot3_gazebo'),
        'worlds', 
        'turtlebot3_autorace_stage_2.world'
    )
    
    # 완전한 자율주행 시스템
    complete_autorace_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_autorace_core'),
            '/launch/autorace_complete.launch.py'
        ]),
        launch_arguments={'use_sim_time': 'true'}.items()
    )
    
    # 추가 센서 시뮬레이션
    sensor_nodes = [
        Node(
            package='gazebo_ros',
            executable='libgazebo_ros_range.so',
            name='sonar_sensor',
            parameters=[{
                'frame_id': 'sonar_link',
                'radiation_type': 'ultrasound',
                'sensor_topic': '/sensor/sonar',
                'min_range': 0.02,
                'max_range': 2.0,
            }]
        )
    ]
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='true'),
        DeclareLaunchArgument('gui', default_value='true'),
        DeclareLaunchArgument('recording', default_value='false'),
        
        # Gazebo 시뮬레이션
        IncludeLaunchDescription(
            PythonLaunchDescriptionSource([
                get_package_share_directory('gazebo_ros'),
                '/launch/gazebo.launch.py'
            ]),
            launch_arguments={
                'world': world_file,
                'gui': LaunchConfiguration('gui'),
                'recording': LaunchConfiguration('recording'),
            }.items()
        ),
        
        # 완전한 자율주행 시스템
        complete_autorace_launch,
        
        # 센서 노드들
        *sensor_nodes,
    ])
```

### 5.3 멀티 로봇 시뮬레이션

#### 5.3.1 `multi_robot.launch.py` - 다중 로봇 시뮬레이션

```python
def generate_launch_description():
    # 로봇 수량과 위치 설정
    robot_configs = [
        {'name': 'robot1', 'x': '0.0', 'y': '0.0', 'z': '0.01', 'yaw': '0.0'},
        {'name': 'robot2', 'x': '2.0', 'y': '0.0', 'z': '0.01', 'yaw': '0.0'},
        {'name': 'robot3', 'x': '4.0', 'y': '0.0', 'z': '0.01', 'yaw': '0.0'},
    ]
    
    # 각 로봇별 노드 생성
    robot_nodes = []
    for config in robot_configs:
        namespace = config['name']
        
        # 로봇 상태 퍼블리셔
        robot_state_publisher = Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            namespace=namespace,
            parameters=[{
                'robot_description': Command(['xacro ', 
                    get_package_share_directory('turtlebot3_description'),
                    '/urdf/turtlebot3_waffle_pi.urdf.xacro']),
                'use_sim_time': True,
            }]
        )
        
        # Gazebo 스폰
        spawn_robot = Node(
            package='gazebo_ros',
            executable='spawn_entity.py',
            arguments=[
                '-entity', config['name'],
                '-topic', f'/{namespace}/robot_description',
                '-x', config['x'],
                '-y', config['y'],
                '-z', config['z'],
                '-Y', config['yaw'],
            ],
            output='screen'
        )
        
        # TurtleBot3 노드
        turtlebot3_node = Node(
            package='turtlebot3_node',
            executable='turtlebot3_ros',
            namespace=namespace,
            parameters=[{
                'use_sim_time': True,
                'namespace': namespace,
            }],
            remappings=[
                ('/tf', 'tf'),
                ('/tf_static', 'tf_static'),
            ]
        )
        
        robot_nodes.extend([robot_state_publisher, spawn_robot, turtlebot3_node])
    
    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='true'),
        DeclareLaunchArgument('world_name', default_value='empty_world'),
        
        # Gazebo 서버
        IncludeLaunchDescription(
            PythonLaunchDescriptionSource([
                get_package_share_directory('gazebo_ros'),
                '/launch/gazebo.launch.py'
            ]),
            launch_arguments={
                'world': [get_package_share_directory('turtlebot3_gazebo'), 
                         '/worlds/', LaunchConfiguration('world_name'), '.world']
            }.items()
        ),
        
        # 모든 로봇 노드들
        *robot_nodes,
    ])
```

---

## 6. Launch File 의존성 구조 및 실행 순서

### 6.1 하드웨어 실행 의존성 그래프

```
robot.launch.py
├── turtlebot3_state_publisher.launch.py
│   ├── robot_state_publisher (URDF 로딩)
│   └── joint_state_publisher
├── LDS 센서 Launch (모델별)
│   ├── hlds_laser.launch.py (LDS-01)
│   ├── ld08.launch.py (LDS-02)
│   └── single_lidar_node.launch.py (LDS-03)
└── turtlebot3_ros (메인 노드)
    ├── OpenCR 통신
    ├── 모터 제어
    ├── 센서 데이터
    └── cmd_vel 구독
```

### 6.2 자율주행 시스템 의존성

```
autorace_complete.launch.py
├── detect_*.launch.py (병렬 실행)
│   ├── detect_lane.launch.py
│   ├── detect_traffic_light.launch.py  
│   ├── detect_sign.launch.py
│   └── detect_level_crossing.launch.py
├── mission_*.launch.py (조건부 실행)
│   ├── mission_parking.launch.py
│   ├── mission_level_crossing.launch.py
│   ├── mission_construction.launch.py
│   └── mission_tunnel.launch.py
└── core_node_controller (중앙 제어)
```

### 6.3 Navigation2 시스템 의존성

```
navigation2.launch.py
├── nav2_bringup (Nav2 스택)
│   ├── controller_server (경로 추종)
│   ├── planner_server (경로 계획)
│   ├── recoveries_server (복구 행동)
│   ├── bt_navigator (행동 트리)
│   ├── waypoint_follower (웨이포인트)
│   └── lifecycle_manager (노드 생명주기)
├── map_server.launch.py
│   └── nav2_map_server (지도 서버)
└── localization (위치 추정)
    ├── amcl (Adaptive Monte Carlo Localization)
    └── robot_localization (센서 융합)
```

### 6.4 SLAM 시스템 의존성

```
cartographer.launch.py
├── cartographer_node (메인 SLAM)
│   ├── /scan (LiDAR 데이터)
│   ├── /imu (관성 센서)
│   ├── /odom (주행 거리)
│   └── /tf (좌표 변환)
├── cartographer_occupancy_grid_node
│   └── /map (점유 격자 지도)
└── rviz2 (시각화)
    └── cartographer.rviz (설정 파일)
```

### 6.5 시뮬레이션 환경 의존성

```
gazebo_simulation.launch.py
├── gazebo_ros (Gazebo 서버/클라이언트)
│   ├── gzserver (물리 시뮬레이션)
│   ├── gzclient (GUI)
│   └── world_file (환경 설정)
├── robot_state_publisher
│   └── URDF/Xacro (로봇 모델)
├── spawn_entity (로봇 스폰)
└── sensor_plugins (센서 시뮬레이션)
    ├── camera_plugin
    ├── lidar_plugin
    ├── imu_plugin
    └── contact_plugin
```

---

## 7. Launch File 실행 가이드

### 7.1 하드웨어 로봇 실행 순서

#### 7.1.1 기본 로봇 실행
```bash
# 1. OpenCR 펌웨어 업로드 (최초 1회)
ros2 run turtlebot3_bringup opencr_update.py

# 2. 환경변수 설정
export TURTLEBOT3_MODEL=waffle_pi
export LDS_MODEL=LDS-02  # 또는 LDS-01, LDS-03

# 3. 로봇 실행
ros2 launch turtlebot3_bringup robot.launch.py

# 4. 원격 조작 (별도 터미널)
ros2 run turtlebot3_teleop teleop_keyboard
```

#### 7.1.2 카메라 추가 실행
```bash
# 카메라가 있는 경우
ros2 launch turtlebot3_bringup robot.launch.py
ros2 launch turtlebot3_bringup camera.launch.py
```

### 7.2 SLAM 및 Navigation 실행 순서

#### 7.2.1 지도 제작 (SLAM)
```bash
# 1. 로봇 실행 (하드웨어)
ros2 launch turtlebot3_bringup robot.launch.py

# 2. SLAM 실행
ros2 launch turtlebot3_cartographer cartographer.launch.py

# 3. 원격 조작으로 탐색
ros2 run turtlebot3_teleop teleop_keyboard

# 4. 지도 저장
ros2 run nav2_map_server map_saver_cli -f ~/map
```

#### 7.2.2 자율 내비게이션
```bash
# 1. 로봇 실행
ros2 launch turtlebot3_bringup robot.launch.py

# 2. Navigation2 실행
ros2 launch turtlebot3_navigation2 navigation2.launch.py map:=$HOME/map.yaml

# 3. RViz에서 목적지 설정
# - 2D Pose Estimate로 초기 위치 설정
# - 2D Nav Goal로 목적지 설정
```

### 7.3 자율주행 실행 순서

#### 7.3.1 라인 트래킹 모드
```bash
# 1. 로봇과 카메라 실행
ros2 launch turtlebot3_bringup robot.launch.py
ros2 launch turtlebot3_bringup camera.launch.py

# 2. 라인 감지 실행
ros2 launch turtlebot3_autorace_detect detect_lane.launch.py

# 3. 라인 트래킹 제어
ros2 launch turtlebot3_autorace_driving driving_lane_following.launch.py
```

#### 7.3.2 완전 자율주행 모드
```bash
# 1. 모든 하드웨어 실행
ros2 launch turtlebot3_bringup robot.launch.py
ros2 launch turtlebot3_bringup camera.launch.py

# 2. 완전 자율주행 시스템 실행
ros2 launch turtlebot3_autorace_core autorace_complete.launch.py

# 3. 자율주행 모드 활성화 (별도 터미널)
ros2 service call /core/set_mode std_srvs/srv/SetBool "{data: true}"
```

### 7.4 시뮬레이션 실행 순서

#### 7.4.1 기본 Gazebo 시뮬레이션
```bash
# 1. 환경변수 설정
export TURTLEBOT3_MODEL=waffle_pi

# 2. Gazebo 월드 실행
ros2 launch turtlebot3_gazebo empty_world.launch.py

# 3. 원격 조작
ros2 run turtlebot3_teleop teleop_keyboard
```

#### 7.4.2 자율주행 시뮬레이션
```bash
# 1. 자율주행 트랙 실행
ros2 launch turtlebot3_gazebo autorace_stage_1.launch.py

# 2. 자율주행 감지 시스템
ros2 launch turtlebot3_autorace_detect detect_lane.launch.py use_sim_time:=true

# 3. 자율주행 제어
ros2 launch turtlebot3_autorace_driving driving_lane_following.launch.py use_sim_time:=true
```

---

## 8. 커스텀 Launch File 작성 가이드

### 8.1 기본 Launch File 구조

```python
#!/usr/bin/env python3

import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.conditions import IfCondition, UnlessCondition
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PythonExpression
from launch_ros.actions import Node, SetParameter

def generate_launch_description():
    # 1. 패키지 디렉터리 얻기
    package_dir = get_package_share_directory('your_package')
    
    # 2. Launch 인수 선언
    use_sim_time_arg = DeclareLaunchArgument(
        'use_sim_time',
        default_value='false',
        description='Use simulation time if true'
    )
    
    robot_model_arg = DeclareLaunchArgument(
        'robot_model',
        default_value='waffle_pi',
        choices=['burger', 'waffle', 'waffle_pi'],
        description='TurtleBot3 model type'
    )
    
    # 3. Launch 설정 값
    use_sim_time = LaunchConfiguration('use_sim_time')
    robot_model = LaunchConfiguration('robot_model')
    
    # 4. 조건부 설정
    config_file = os.path.join(
        package_dir, 'config', 
        PythonExpression(['"', robot_model, '.yaml"'])
    )
    
    # 5. 노드 정의
    your_node = Node(
        package='your_package',
        executable='your_executable',
        name='your_node_name',
        parameters=[
            config_file,
            {'use_sim_time': use_sim_time}
        ],
        remappings=[
            ('/input_topic', '/remapped_input'),
            ('/output_topic', '/remapped_output'),
        ],
        arguments=['--ros-args', '--log-level', 'INFO'],
        output='screen',
        condition=IfCondition(use_sim_time)  # 조건부 실행
    )
    
    # 6. 다른 Launch 파일 포함
    included_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('other_package'),
            '/launch/other.launch.py'
        ]),
        launch_arguments={
            'use_sim_time': use_sim_time,
            'robot_model': robot_model,
        }.items()
    )
    
    # 7. Launch Description 반환
    return LaunchDescription([
        # Launch 인수들
        use_sim_time_arg,
        robot_model_arg,
        
        # 글로벌 파라미터 설정
        SetParameter(name='use_sim_time', value=use_sim_time),
        
        # 포함된 Launch 파일들
        included_launch,
        
        # 노드들
        your_node,
    ])
```

### 8.2 고급 Launch 기능

#### 8.2.1 조건부 실행 (Conditional Execution)

```python
from launch.conditions import IfCondition, UnlessCondition
from launch.substitutions import LaunchConfiguration

# 조건부 노드 실행
conditional_node = Node(
    package='example_package',
    executable='example_node',
    condition=IfCondition(LaunchConfiguration('enable_feature'))
)

# 반대 조건 실행
opposite_node = Node(
    package='example_package', 
    executable='fallback_node',
    condition=UnlessCondition(LaunchConfiguration('enable_feature'))
)
```

#### 8.2.2 동적 파라미터 설정

```python
from launch.actions import OpaqueFunction
from launch.substitutions import LaunchConfiguration

def create_dynamic_config(context):
    robot_model = LaunchConfiguration('robot_model').perform(context)
    
    if robot_model == 'waffle_pi':
        return [Node(
            package='camera_driver',
            executable='camera_node',
            parameters=[{'camera_enabled': True}]
        )]
    else:
        return []

# Launch Description에 추가
return LaunchDescription([
    DeclareLaunchArgument('robot_model', default_value='burger'),
    OpaqueFunction(function=create_dynamic_config),
])
```

#### 8.2.3 네임스페이스 관리

```python
from launch_ros.actions import PushRosNamespace

return LaunchDescription([
    # 네임스페이스 설정
    PushRosNamespace(LaunchConfiguration('namespace')),
    
    # 네임스페이스 내 노드들
    Node(package='pkg1', executable='node1'),
    Node(package='pkg2', executable='node2'),
])
```

### 8.3 Launch File 디버깅 팁

#### 8.3.1 로그 레벨 설정
```python
# 개별 노드 로그 레벨
Node(
    package='your_package',
    executable='your_node', 
    arguments=['--ros-args', '--log-level', 'DEBUG']
)

# 글로벌 로그 레벨 
SetParameter(name='log_level', value='DEBUG')
```

#### 8.3.2 파라미터 검증
```python
from launch.actions import LogInfo

# 파라미터 값 로그 출력
LogInfo(msg=['Robot model: ', LaunchConfiguration('robot_model')])
```

#### 8.3.3 Launch 파일 구문 검증
```bash
# Launch 파일 문법 검증
ros2 launch --show-args your_package your_launch_file.launch.py

# Launch 파일 구조 확인
ros2 launch --print-description your_package your_launch_file.launch.py
```

---

## 9. 트러블슈팅 가이드

### 9.1 일반적인 Launch 에러

#### 9.1.1 패키지/파일 찾을 수 없음
```bash
# 에러: Package 'turtlebot3_bringup' not found
# 해결책:
source /opt/ros/humble/setup.bash
source ~/turtlebot3_ws/install/setup.bash
colcon build --packages-select turtlebot3_bringup
```

#### 9.1.2 포트 접근 권한 에러
```bash
# 에러: Permission denied: '/dev/ttyACM0'
# 해결책:
sudo usermod -aG dialout $USER
sudo chmod 666 /dev/ttyACM0
```

#### 9.1.3 TF 프레임 에러
```bash
# TF 트리 확인
ros2 run tf2_tools view_frames
ros2 run tf2_ros tf2_echo base_link odom
```

### 9.2 자율주행 관련 에러

#### 9.2.1 카메라 캘리브레이션 에러
```bash
# 카메라 토픽 확인
ros2 topic list | grep camera
ros2 topic hz /camera/image_raw

# 캘리브레이션 파일 확인
ls -la ~/turtlebot3_ws/install/turtlebot3_autorace_camera/share/turtlebot3_autorace_camera/camera_info/
```

#### 9.2.2 차선 검출 실패
```bash
# HSV 파라미터 조정
rqt_reconfigure
# 또는 파라미터 파일 수정
vim ~/turtlebot3_ws/install/turtlebot3_autorace_detect/share/turtlebot3_autorace_detect/param/lane/
```

### 9.3 시뮬레이션 관련 에러

#### 9.3.1 Gazebo 실행 실패
```bash
# Gazebo 환경 초기화
killall -9 gzserver gzclient
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:~/turtlebot3_ws/install/turtlebot3_gazebo/share/turtlebot3_gazebo/models
```

#### 9.3.2 로봇 스폰 실패
```bash
# URDF 파일 검증
check_urdf ~/turtlebot3_ws/install/turtlebot3_description/share/turtlebot3_description/urdf/turtlebot3_waffle_pi.urdf
```

---

## 10. 성능 최적화 및 모니터링

### 10.1 시스템 모니터링

#### 10.1.1 노드 성능 모니터링
```bash
# CPU 사용량 확인
ros2 run ros2_profiler profiler_node

# 메모리 사용량 확인  
ros2 topic hz /your_topic
ros2 topic bw /your_topic

# 토픽 지연시간 측정
ros2 run demo_nodes_cpp listener
```

#### 10.1.2 네트워크 트래픽 모니터링
```bash
# DDS 통신 상태 확인
ros2 daemon stop
ros2 daemon start

# QoS 프로파일 확인
ros2 topic info /your_topic --verbose
```

### 10.2 Launch File 최적화

#### 10.2.1 노드 시작 순서 최적화
```python
# 의존성에 따른 순차 실행
from launch.actions import RegisterEventHandler, EmitEvent
from launch.event_handlers import OnProcessStart
from launch.events import Shutdown

# 첫 번째 노드
first_node = Node(package='pkg1', executable='node1')

# 두 번째 노드 (첫 번째 노드 시작 후)
second_node = Node(package='pkg2', executable='node2')

# 이벤트 핸들러 등록
start_second_after_first = RegisterEventHandler(
    OnProcessStart(
        target_action=first_node,
        on_start=[second_node]
    )
)
```

#### 10.2.2 리소스 사용량 제한
```python
# CPU/메모리 제한 설정 (Docker/systemd 환경)
Node(
    package='heavy_computation',
    executable='compute_node',
    additional_env={'OMP_NUM_THREADS': '2'},  # OpenMP 스레드 제한
    parameters=[{'max_memory_mb': 512}]       # 메모리 사용량 제한
)
```

---

## 결론

본 문서는 TurtleBot3 LineTracking 워크스페이스의 33개 Launch 파일에 대한 종합적인 분석과 사용 가이드를 제공합니다. 각 Launch 파일의 구조, 파라미터, 의존성을 상세히 설명하여 효율적인 로봇 시스템 구축과 자율주행 개발을 지원합니다.

### 주요 특징:
- **하드웨어 통합**: OpenCR, 센서, 액추에이터의 체계적 관리
- **자율주행 기능**: 차선 추종, 교통 신호 인식, 미션 수행
- **시뮬레이션 지원**: Gazebo 기반 가상 환경 테스팅
- **확장성**: 모듈화된 구조로 기능 추가/수정 용이
- **디버깅 지원**: 포괄적인 로깅 및 모니터링 기능

이 문서를 통해 TurtleBot3 시스템의 전체적인 이해와 효과적인 활용이 가능할 것입니다.

### 5.1 기본 시뮬레이션 Launch Files

#### 5.1.1 `empty_world.launch.py` - 빈 환경

**파일 위치:** `src/turtlebot3_simulations/turtlebot3_gazebo/launch/empty_world.launch.py`

```python
def generate_launch_description():
    # Gazebo 월드 파일 경로
    world_file_name = 'empty_world.world'
    world_path = os.path.join(
        get_package_share_directory('turtlebot3_gazebo'),
        'worlds',
        world_file_name
    )
    
    # Gazebo 서버 실행
    gzserver_cmd = ExecuteProcess(
        cmd=['gzserver',
             '--verbose',
             '-s', 'libgazebo_ros_init.so',
             '-s', 'libgazebo_ros_factory.so',
             world_path],
        output='screen'
    )
    
    # Gazebo 클라이언트 실행 (GUI)
    gzclient_cmd = ExecuteProcess(
        cmd=['gzclient'],
        output='screen',
        condition=IfCondition(LaunchConfiguration('gui'))
    )
    
    # 로봇 모델 스폰
    robot_state_publisher_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_gazebo'),
            '/launch/robot_state_publisher.launch.py'
        ]),
        launch_arguments={'use_sim_time': 'true'}.items()
    )
    
    spawn_turtlebot_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_gazebo'),
            '/launch/spawn_turtlebot3.launch.py'
        ]),
        launch_arguments={
            'x_pose': LaunchConfiguration('x_pose'),
            'y_pose': LaunchConfiguration('y_pose'),
        }.items()
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('gui', default_value='true'),
        DeclareLaunchArgument('x_pose', default_value='0.0'),
        DeclareLaunchArgument('y_pose', default_value='0.0'),
        
        gzserver_cmd,
        gzclient_cmd,
        robot_state_publisher_cmd,
        spawn_turtlebot_cmd,
    ])
```

#### 5.1.2 `turtlebot3_world.launch.py` - 기본 테스트 환경

```python
def generate_launch_description():
    # TurtleBot3 월드 파일
    world_file_name = 'turtlebot3_world.world'
    world_path = os.path.join(
        get_package_share_directory('turtlebot3_gazebo'),
        'worlds',
        world_file_name
    )
    
    # Gazebo 실행
    gazebo_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('gazebo_ros'),
            '/launch/gazebo.launch.py'
        ]),
        launch_arguments={
            'world': world_path,
            'verbose': 'true',
            'gui': LaunchConfiguration('gui'),
        }.items()
    )
    
    # TurtleBot3 스폰
    spawn_turtlebot_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_gazebo'),
            '/launch/spawn_turtlebot3.launch.py'
        ]),
        launch_arguments={
            'x_pose': '-2.0',
            'y_pose': '-0.5',
            'z_pose': '0.01',
        }.items()
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('gui', default_value='true'),
        gazebo_cmd,
        spawn_turtlebot_cmd,
    ])
```

### 5.2 자율주행 시뮬레이션 Launch Files

#### 5.2.1 `turtlebot3_autorace_2020.launch.py` - 자율주행 트랙

```python
def generate_launch_description():
    # 자율주행 트랙 월드 파일
    world_file_name = 'turtlebot3_autorace_2020.world'
    world_path = os.path.join(
        get_package_share_directory('turtlebot3_gazebo'),
        'worlds',
        world_file_name
    )
    
    # Gazebo와 로봇 스폰
    gazebo_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_gazebo'),
            '/launch/empty_world.launch.py'
        ]),
        launch_arguments={
            'world': world_path,
            'gui': LaunchConfiguration('gui'),
        }.items()
    )
    
    # 자율주행 기능 활성화
    autorace_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_autorace'),
            '/launch/autorace_complete.launch.py'
        ]),
        launch_arguments={
            'use_sim_time': 'true',
            'race_mode': LaunchConfiguration('race_mode'),
        }.items()
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('gui', default_value='true'),
        DeclareLaunchArgument('race_mode', default_value='simulation'),
        
        gazebo_launch,
        autorace_launch,
    ])
```

### 5.3 멀티 로봇 시뮬레이션

#### 5.3.1 `multi_robot.launch.py` - 다중 로봇 환경

```python
def generate_launch_description():
    # 로봇 수량 및 설정
    num_robots = LaunchConfiguration('num_robots')
    robot_name_prefix = LaunchConfiguration('robot_name_prefix')
    
    # 각 로봇의 초기 위치 설정
    robot_positions = [
        {'x': '0.0', 'y': '0.0', 'z': '0.01'},
        {'x': '2.0', 'y': '0.0', 'z': '0.01'},
        {'x': '4.0', 'y': '0.0', 'z': '0.01'},
        {'x': '6.0', 'y': '0.0', 'z': '0.01'},
    ]
    
    # 다중 로봇 스폰 명령들
    spawn_robots_cmds = []
    
    for i in range(4):  # 최대 4대 로봇 지원
        robot_name = f'{robot_name_prefix}_{i}'
        spawn_cmd = IncludeLaunchDescription(
            PythonLaunchDescriptionSource([
                get_package_share_directory('turtlebot3_gazebo'),
                '/launch/spawn_turtlebot3.launch.py'
            ]),
            launch_arguments={
                'robot_name': robot_name,
                'x_pose': robot_positions[i]['x'],
                'y_pose': robot_positions[i]['y'],
                'z_pose': robot_positions[i]['z'],
            }.items(),
            condition=IfCondition(
                PythonExpression([str(i), ' < ', num_robots])
            )
        )
        spawn_robots_cmds.append(spawn_cmd)
    
    # 기본 월드 실행
    world_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_gazebo'),
            '/launch/turtlebot3_world.launch.py'
        ])
    )
    
    return LaunchDescription([
        DeclareLaunchArgument('num_robots', default_value='2'),
        DeclareLaunchArgument('robot_name_prefix', default_value='tb3'),
        
        world_launch,
        *spawn_robots_cmds,
    ])
```

### 5.4 강화학습 환경 Launch Files

#### DQN 학습 환경들

```python
# turtlebot3_dqn_stage1.launch.py
def generate_launch_description():
    # DQN Stage 1 환경 (단순 환경)
    world_file = 'turtlebot3_dqn_stage1.world'
    
    # 강화학습용 특별 설정
    rl_params = {
        'max_episode_steps': 500,
        'reward_function': 'sparse',
        'observation_space': 'lidar_only',
        'action_space': 'discrete',
    }
    
    # DQN 에이전트 노드
    dqn_agent_node = Node(
        package='turtlebot3_dqn',
        executable='dqn_agent',
        name='dqn_agent',
        output='screen',
        parameters=[rl_params]
    )
    
    # Gazebo 환경 실행
    gazebo_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            get_package_share_directory('turtlebot3_gazebo'),
            '/launch/empty_world.launch.py'
        ]),
        launch_arguments={'world': world_file}.items()
    )
    
    return LaunchDescription([
        gazebo_launch,
        dqn_agent_node,
    ])
```

---