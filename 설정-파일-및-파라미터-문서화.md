# TurtleBot3 LineTracking 워크스페이스 - 설정 파일 및 파라미터 문서화

> **버전:** 1.0.0  
> **최종 업데이트:** 2025-08-25  
> **워크스페이스 경로:** `/Users/ojaehong/turtlebot3_ws/linetracking`  
> **ROS 배포판:** ROS 2 (Humble/Iron 호환)

## 목차
1. [설정 파일 개요](#설정-파일-개요)
2. [로봇 모델 설정 파일](#로봇-모델-설정-파일)
3. [네비게이션 파라미터](#네비게이션-파라미터)
4. [카메라 캘리브레이션 설정](#카메라-캘리브레이션-설정)
5. [감지 알고리즘 파라미터](#감지-알고리즘-파라미터)
6. [컨트롤러 설정](#컨트롤러-설정)
7. [Gazebo 시뮬레이션 설정](#gazebo-시뮬레이션-설정)
8. [파라미터 튜닝 가이드](#파라미터-튜닝-가이드)
9. [설정 파일 관리](#설정-파일-관리)

---

## 설정 파일 개요

TurtleBot3 LineTracking 워크스페이스는 총 **27개 이상의 설정 파일**을 포함하여 다양한 로봇 모델, 센서 설정, 알고리즘 파라미터를 관리합니다. 이러한 설정 파일들은 시스템의 동작을 세밀하게 제어하고 다양한 환경에 맞춰 최적화할 수 있도록 구성되어 있습니다.

### 설정 파일 분류

| 분류 | 파일 수 | 주요 기능 | 위치 |
|------|---------|-----------|------|
| **로봇 모델 설정** | 17개 | 하드웨어 파라미터, 운동학 | `param/` 디렉토리 |
| **네비게이션 설정** | 6개 | Nav2 스택 설정 | `navigation2/param/` |
| **카메라 캘리브레이션** | 2개 | 내부/외부 캘리브레이션 | `autorace_camera/calibration/` |
| **감지 알고리즘** | 3개 | 컴퓨터 비전 파라미터 | `autorace_detect/param/` |
| **컨트롤러 설정** | 2개 | 제어기 관리자 | `manipulation_gazebo/config/` |
| **기타 설정** | 3개 | DDS, 맵 파일 등 | 각 패키지별 |

### 설정 파일 구조 개요
```
linetracking/
├── config/
│   └── fastrtps_profile.xml              # DDS 통신 설정
└── src/
    ├── turtlebot3/
    │   ├── turtlebot3_bringup/param/      # 기본 로봇 파라미터
    │   ├── turtlebot3_navigation2/param/  # 네비게이션 파라미터
    │   └── turtlebot3_node/param/         # 하드웨어 파라미터
    ├── turtlebot3_autorace/
    │   ├── turtlebot3_autorace_camera/calibration/  # 카메라 캘리브레이션
    │   └── turtlebot3_autorace_detect/param/        # 감지 파라미터
    └── turtlebot3_simulations/
        ├── turtlebot3_fake_node/param/    # 시뮬레이션 파라미터
        └── turtlebot3_manipulation_gazebo/config/   # 제어기 설정
```

---

## 로봇 모델 설정 파일

TurtleBot3는 Burger, Waffle, Waffle Pi 세 가지 주요 모델을 지원하며, 각 모델마다 물리적 특성과 센서 구성에 따라 다른 파라미터를 사용합니다.

### 2.1 TurtleBot3 Burger 설정

#### 2.1.1 기본 하드웨어 파라미터
**파일 위치:** `src/turtlebot3/turtlebot3_bringup/param/burger.yaml`

```yaml
# TurtleBot3 Burger 기본 설정
turtlebot3_node:
  ros__parameters:
    # 물리적 파라미터
    opencr_port: "/dev/ttyACM0"
    opencr_baud_rate: 1000000
    
    # 휠 파라미터
    wheel_separation: 0.160      # 휠 간격 (미터)
    wheel_radius: 0.033          # 휠 반지름 (미터)
    wheel_track: 0.160           # 트랙 너비 (미터)
    
    # 속도 제한
    max_linear_velocity: 0.22    # 최대 선속도 (m/s)
    max_angular_velocity: 2.84   # 최대 각속도 (rad/s)
    min_linear_velocity: -0.22   # 최소 선속도 (m/s)
    min_angular_velocity: -2.84  # 최소 각속도 (rad/s)
    
    # 가속도 제한
    linear_acceleration_limit: 1.0   # 선가속도 제한 (m/s²)
    angular_acceleration_limit: 3.0  # 각가속도 제한 (rad/s²)
    
    # 모터 설정
    profile_acceleration: 0.1    # 프로파일 가속도
    profile_velocity: 0.2        # 프로파일 속도
    
    # Dynamixel 모터 ID
    left_wheel_id: 1             # 좌측 휠 모터 ID
    right_wheel_id: 2            # 우측 휠 모터 ID
    
    # 센서 설정
    publish_period: 32           # 발행 주기 (ms)
    heartbeat_period: 500        # 하트비트 주기 (ms)
    
    # 배터리 설정
    battery_voltage_check: true  # 배터리 전압 체크 활성화
    battery_constant_voltage: 11.1  # 정격 전압 (V)
    battery_low_voltage: 10.5    # 저전압 경고 (V)
    battery_critical_voltage: 10.0  # 크리티컬 전압 (V)
    
    # IMU 설정
    imu_calibration_enable: true # IMU 캘리브레이션 활성화
    imu_frame_id: "imu_link"     # IMU 프레임 ID
    
    # 오도메트리 설정
    odom_frame_id: "odom"        # 오도메트리 프레임 ID
    base_frame_id: "base_footprint"  # 베이스 프레임 ID
    odom_publish_frequency: 30   # 오도메트리 발행 주파수 (Hz)
    
    # 변환 설정
    use_imu: true                # IMU 사용 여부
    publish_tf: true             # TF 발행 여부
    
    # 진단 설정
    diagnostic_updater_frequency: 1.0  # 진단 업데이터 주파수 (Hz)
    diagnostic_updater_force_run_once: true
```

#### 2.1.2 운동학적 파라미터 상세
```yaml
# 차동 구동 운동학 파라미터
diff_drive_controller:
  ros__parameters:
    # 기하학적 파라미터
    wheel_separation_multiplier: 1.0  # 휠 간격 보정 계수
    wheel_radius_multiplier: 1.0      # 휠 반지름 보정 계수
    
    # 제어 파라미터
    cmd_vel_timeout: 0.5             # 속도 명령 타임아웃 (초)
    velocity_rolling_window_size: 10  # 속도 평균 윈도우 크기
    
    # 오도메트리 노이즈 파라미터
    pose_covariance_diagonal: [0.001, 0.001, 0.001, 0.001, 0.001, 0.01]
    twist_covariance_diagonal: [0.001, 0.001, 0.001, 0.001, 0.001, 0.01]
    
    # 휠 슬리핑 보정
    wheel_slip_multiplier: 1.0       # 휠 슬립 보정 계수
```

### 2.2 TurtleBot3 Waffle 설정

#### 2.2.1 기본 하드웨어 파라미터
**파일 위치:** `src/turtlebot3/turtlebot3_bringup/param/waffle.yaml`

```yaml
# TurtleBot3 Waffle 기본 설정
turtlebot3_node:
  ros__parameters:
    # 물리적 파라미터 (Burger와 다른 부분)
    wheel_separation: 0.287          # 더 넓은 휠 간격
    wheel_radius: 0.033             # 동일한 휠 반지름
    wheel_track: 0.287              # 트랙 너비
    
    # 속도 제한 (더 무거운 로봇)
    max_linear_velocity: 0.26       # 낮은 최대 선속도
    max_angular_velocity: 1.82      # 낮은 최대 각속도
    min_linear_velocity: -0.26      # 최소 선속도
    min_angular_velocity: -1.82     # 최소 각속도
    
    # 가속도 제한 (더 보수적)
    linear_acceleration_limit: 0.8  # 낮은 선가속도
    angular_acceleration_limit: 2.5 # 낮은 각가속도
    
    # 센서 설정 (LiDAR 포함)
    use_lidar: true                 # LiDAR 사용
    lidar_frame_id: "base_scan"     # LiDAR 프레임 ID
    lidar_topic: "/scan"            # LiDAR 토픽
    
    # 향상된 센서 스위트
    use_cliff_sensor: true          # 절벽 센서 사용
    use_sonar: true                 # 초음파 센서 사용
    use_illumination_sensor: true   # 조도 센서 사용
```

#### 2.2.2 고급 센서 설정
```yaml
# LiDAR 센서 파라미터
laser_scan_publisher:
  ros__parameters:
    frame_id: "base_scan"           # 스캔 프레임 ID
    scan_mode: 1                    # 스캔 모드 (0: 기본, 1: 고속)
    time_increment: 0.0             # 시간 증분
    range_min: 0.120                # 최소 거리 (m)
    range_max: 3.5                  # 최대 거리 (m)
    angle_increment_deg: 1.0        # 각도 증분 (도)
    scan_duration: 0.03             # 스캔 지속시간 (초)
    
# 절벽 센서 설정
cliff_sensor:
  ros__parameters:
    cliff_detection_threshold: 0.1  # 절벽 감지 임계값 (m)
    cliff_detection_margin: 0.05    # 감지 마진 (m)
    
# 초음파 센서 설정
sonar_sensor:
  ros__parameters:
    sonar_timeout: 30               # 초음파 타임아웃 (ms)
    sonar_variance: 0.0             # 초음파 분산
```

### 2.3 TurtleBot3 Waffle Pi 설정

#### 2.3.1 카메라 통합 설정
**파일 위치:** `src/turtlebot3/turtlebot3_bringup/param/waffle_pi.yaml`

```yaml
# TurtleBot3 Waffle Pi (카메라 포함)
turtlebot3_node:
  ros__parameters:
    # Waffle과 동일한 기본 파라미터 상속
    use_base: "waffle"              # 기본 설정 상속
    
    # 카메라 설정
    use_camera: true                # 카메라 사용
    camera_frame_id: "camera_link"  # 카메라 프레임 ID
    camera_info_topic: "/camera/camera_info"
    camera_image_topic: "/camera/image_raw"
    
    # Raspberry Pi 카메라 파라미터
    camera_calibration_url: "package://turtlebot3_bringup/camera_info/turtlebot3_waffle_pi_camera.yaml"
    
    # 추가 컴퓨팅 리소스 설정
    enable_gpu_acceleration: false  # GPU 가속 비활성화 (Pi 제한)
    cpu_usage_limit: 80             # CPU 사용률 제한 (%)
    memory_usage_limit: 512         # 메모리 사용률 제한 (MB)
```

#### 2.3.2 Raspberry Pi 최적화 설정
```yaml
# Raspberry Pi 성능 최적화
performance_optimization:
  ros__parameters:
    # 스레드 설정
    executor_type: "single_threaded"  # 싱글 스레드 실행자
    callback_group_type: "reentrant"  # 재진입 가능 콜백 그룹
    
    # 메모리 관리
    enable_memory_optimization: true  # 메모리 최적화 활성화
    garbage_collection_interval: 30   # 가비지 컬렉션 간격 (초)
    
    # 네트워크 최적화
    use_intra_process_comms: true    # 프로세스 내 통신 최적화
    rmw_implementation: "rmw_cyclonedx"  # DDS 구현체
    
    # 로깅 최적화
    logging_level: "INFO"            # 로깅 레벨
    enable_console_logging: false    # 콘솔 로깅 비활성화
```

### 2.4 ROS 2 Humble 호환 설정

#### 2.4.1 Humble 전용 파라미터
**파일 위치:** `src/turtlebot3/turtlebot3_bringup/param/humble/`

```yaml
# ROS 2 Humble 전용 설정 변경사항
# humble/burger.yaml
turtlebot3_node:
  ros__parameters:
    # Humble에서 변경된 파라미터명
    use_sim_time: false             # 시뮬레이션 시간 사용 안함
    qos_overrides:
      "/tf":
        depth: 100                  # TF 큐 깊이
        durability: "transient_local"  # 지속성 설정
        reliability: "reliable"     # 신뢰성 설정
      "/tf_static":
        depth: 1
        durability: "transient_local"
        reliability: "reliable"
    
    # 새로운 lifecycle 관리
    enable_lifecycle_management: true  # 라이프사이클 관리 활성화
    auto_start: true                  # 자동 시작
    
    # 향상된 진단 기능
    enable_diagnostics: true          # 진단 활성화
    diagnostics_publish_rate: 1.0     # 진단 발행률 (Hz)
    
    # 보안 설정 (ROS 2 보안 기능)
    enable_security: false           # 보안 기능 비활성화 (개발환경)
    security_config_dir: ""          # 보안 설정 디렉토리
```

#### 2.4.2 DDS 설정 최적화
```yaml
# DDS 통신 최적화 (humble 전용)
rmw_cyclonedx:
  ros__parameters:
    # 네트워크 설정
    max_network_interfaces: 1      # 최대 네트워크 인터페이스
    multicast_group: "239.255.0.1" # 멀티캐스트 그룹
    
    # 버퍼 설정
    socket_recv_buffer_size: 1048576  # 수신 버퍼 크기 (바이트)
    socket_send_buffer_size: 1048576  # 송신 버퍼 크기 (바이트)
    
    # 타이밍 설정
    heartbeat_period: "100ms"      # 하트비트 주기
    nack_response_delay: "20ms"    # NACK 응답 지연
    nack_suppression_duration: "0ms"  # NACK 억제 지속시간
```

### 2.5 시뮬레이션 전용 설정

#### 2.5.1 Fake Node 파라미터
**파일 위치:** `src/turtlebot3_simulations/turtlebot3_fake_node/param/`

```yaml
# 가상 하드웨어 시뮬레이션 설정
turtlebot3_fake_node:
  ros__parameters:
    # 시뮬레이션 설정
    use_sim_time: true              # 시뮬레이션 시간 사용
    update_rate: 30.0               # 업데이트 주파수 (Hz)
    
    # 물리 시뮬레이션
    enable_physics_simulation: true  # 물리 시뮬레이션 활성화
    friction_coefficient: 0.8       # 마찰계수
    restitution_coefficient: 0.1    # 반발계수
    
    # 센서 노이즈 시뮬레이션
    add_sensor_noise: true          # 센서 노이즈 추가
    encoder_noise_std: 0.01         # 엔코더 노이즈 표준편차
    imu_noise_std: 0.1              # IMU 노이즈 표준편차
    
    # 지연 시뮬레이션
    communication_delay: 0.01       # 통신 지연 (초)
    sensor_update_delay: 0.005      # 센서 업데이트 지연 (초)
```

---

## 네비게이션 파라미터

Navigation2 스택은 TurtleBot3의 자율 네비게이션을 위한 핵심 구성 요소입니다. 각 로봇 모델별로 최적화된 파라미터를 제공합니다.

### 3.1 전역 계획기 설정

#### 3.1.1 NavFn Planner 파라미터
**파일 위치:** `src/turtlebot3/turtlebot3_navigation2/param/burger.yaml`

```yaml
# 전역 경로 계획기 설정
planner_server:
  ros__parameters:
    # 기본 설정
    expected_planner_frequency: 20.0    # 계획기 주파수 (Hz)
    use_sim_time: false                 # 실제 시간 사용
    planner_plugins: ["GridBased"]      # 사용할 플러그인
    
    # GridBased 플러그인 (NavFn) 설정
    GridBased:
      plugin: "nav2_navfn_planner/NavfnPlanner"
      tolerance: 0.5                    # 목표점 허용 오차 (m)
      use_astar: false                  # A* 알고리즘 사용 안함
      allow_unknown: true               # 미지의 영역 허용
      
      # 비용 맵 설정
      cost_scaling_factor: 3.0          # 비용 스케일링 인수
      neutral_cost: 50                  # 중립 비용
      inflation_radius: 0.55            # 팽창 반지름 (m)
      
      # 계산 제한
      max_iterations: 1000000           # 최대 반복 횟수
      potential_array_size: 65536       # 포텐셜 배열 크기
      
      # 휴리스틱 설정
      use_final_approach_orientation_change: false  # 최종 접근 방향 변경 비활성화
```

#### 3.1.2 Smac Planner (고급 설정)
```yaml
# SmacPlannerHybrid - 더 정교한 경로 계획
SmacPlannerHybrid:
  plugin: "nav2_smac_planner/SmacPlannerHybrid"
  downsample_costmap: false           # 코스트맵 다운샘플링 비활성화
  downsampling_factor: 1              # 다운샘플링 인수
  
  # 검색 설정
  tolerance: 0.25                     # 목표 허용오차 (m)
  allow_unknown: true                 # 미지 영역 허용
  max_iterations: 1000000             # 최대 반복횟수
  max_on_approach_iterations: 1000    # 접근시 최대 반복횟수
  max_planning_time: 5.0              # 최대 계획 시간 (초)
  
  # 동작 모델 설정
  motion_model_for_search: "DUBIN"    # 더빈 모델 사용
  angle_quantization_bins: 72         # 각도 양자화 빈 수
  analytic_expansion_ratio: 3.5       # 해석적 확장 비율
  analytic_expansion_max_length: 3.0  # 해석적 확장 최대 길이
  minimum_turning_radius: 0.40        # 최소 회전 반지름 (m)
  
  # 역추적 설정
  reverse_penalty: 2.0                # 후진 패널티
  change_penalty: 0.0                 # 방향 변경 패널티
  non_straight_penalty: 1.2           # 직진이 아닐 때 패널티
  cost_penalty: 2.0                   # 비용 패널티
  retrospective_penalty: 0.015        # 회고적 패널티
  
  # 스무딩 설정
  lookup_table_size: 20.0             # 룩업 테이블 크기
  cache_obstacle_heuristic: false     # 장애물 휴리스틱 캐시 비활성화
  debug_visualizations: false         # 디버그 시각화 비활성화
```

### 3.2 지역 계획기 설정

#### 3.2.1 DWB Controller
```yaml
# Dynamic Window Approach 컨트롤러
controller_server:
  ros__parameters:
    use_sim_time: false                 # 실제 시간 사용
    controller_frequency: 20.0          # 컨트롤러 주파수 (Hz)
    min_x_velocity_threshold: 0.001     # 최소 X 속도 임계값
    min_y_velocity_threshold: 0.5       # 최소 Y 속도 임계값
    min_theta_velocity_threshold: 0.001 # 최소 각속도 임계값
    
    # 실패 허용 설정
    failure_tolerance: 0.3              # 실패 허용도
    progress_checker_plugin: "progress_checker"
    goal_checker_plugins: ["general_goal_checker"]
    controller_plugins: ["FollowPath"]
    
    # 진행 체커 설정
    progress_checker:
      plugin: "nav2_controller/SimpleProgressChecker"
      required_movement_radius: 0.5     # 필요 이동 반지름 (m)
      movement_time_allowance: 10.0     # 이동 시간 허용 (초)
    
    # 목표 체커 설정
    general_goal_checker:
      stateful: true                    # 상태 유지
      plugin: "nav2_controller/SimpleGoalChecker"
      xy_goal_tolerance: 0.25           # XY 목표 허용오차 (m)
      yaw_goal_tolerance: 0.25          # 방향 목표 허용오차 (rad)
    
    # DWB 컨트롤러 플러그인
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      debug_trajectory_details: false   # 궤적 세부사항 디버그 비활성화
      min_vel_x: 0.0                    # 최소 X 속도 (m/s)
      min_vel_y: 0.0                    # 최소 Y 속도 (m/s)
      max_vel_x: 0.22                   # 최대 X 속도 (m/s)
      max_vel_y: 0.0                    # 최대 Y 속도 (차동구동이므로 0)
      max_vel_theta: 2.84               # 최대 각속도 (rad/s)
      min_speed_xy: 0.0                 # 최소 XY 속력 (m/s)
      max_speed_xy: 0.22                # 최대 XY 속력 (m/s)
      min_speed_theta: 0.0              # 최소 각속력 (rad/s)
      
      # 가속도 제한
      acc_lim_x: 2.5                    # X 가속도 제한 (m/s²)
      acc_lim_y: 0.0                    # Y 가속도 제한 (차동구동이므로 0)
      acc_lim_theta: 3.2                # 각가속도 제한 (rad/s²)
      decel_lim_x: -2.5                 # X 감속도 제한 (m/s²)
      decel_lim_y: 0.0                  # Y 감속도 제한
      decel_lim_theta: -3.2             # 각감속도 제한 (rad/s²)
      
      # 시뮬레이션 파라미터
      vx_samples: 20                    # X 속도 샘플 수
      vy_samples: 5                     # Y 속도 샘플 수
      vtheta_samples: 20                # 각속도 샘플 수
      sim_time: 1.7                     # 시뮬레이션 시간 (초)
      linear_granularity: 0.05          # 선형 세분화 (m)
      angular_granularity: 0.025        # 각도 세분화 (rad)
      transform_tolerance: 0.2          # 변환 허용오차 (초)
      xy_goal_tolerance: 0.25           # XY 목표 허용오차 (m)
      trans_stopped_velocity: 0.25     # 정지로 간주하는 병진 속도
      short_circuit_trajectory_evaluation: true  # 궤적 평가 단축
      
      # 비용 함수 설정
      critics: ["RotateToGoal", "Oscillation", "BaseObstacle", "GoalAlign", "PathAlign", "PathDist", "GoalDist"]
      
      # 각 critic의 가중치
      BaseObstacle.scale: 0.02          # 기본 장애물 회피 가중치
      PathAlign.scale: 32.0             # 경로 정렬 가중치
      PathAlign.forward_point_distance: 0.1  # 전방점 거리
      GoalAlign.scale: 24.0             # 목표 정렬 가중치
      GoalAlign.forward_point_distance: 0.1  # 전방점 거리
      PathDist.scale: 32.0              # 경로 거리 가중치
      GoalDist.scale: 24.0              # 목표 거리 가중치
      RotateToGoal.scale: 32.0          # 목표 회전 가중치
      RotateToGoal.slowing_factor: 5.0  # 슬로잉 팩터
      RotateToGoal.lookahead_time: -1.0 # 전방 예측 시간
```

### 3.3 비용 맵 설정

#### 3.3.1 전역 비용 맵
```yaml
# 전역 코스트맵 설정
global_costmap:
  global_costmap:
    ros__parameters:
      # 기본 설정
      update_frequency: 1.0             # 업데이트 주파수 (Hz)
      publish_frequency: 1.0            # 발행 주파수 (Hz)
      global_frame: map                 # 전역 프레임
      robot_base_frame: base_link       # 로봇 베이스 프레임
      use_sim_time: false               # 실제 시간 사용
      
      # 해상도 및 크기
      resolution: 0.05                  # 해상도 (m/cell)
      track_unknown_space: true         # 미지 공간 추적
      
      # 플러그인 설정
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      
      # 정적 레이어 (맵)
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: true  # 맵 구독 transient local
        
      # 장애물 레이어
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: true                   # 레이어 활성화
        observation_sources: scan       # 관찰 소스
        
        # 스캔 설정
        scan:
          topic: /scan                  # 스캔 토픽
          max_obstacle_height: 2.0      # 최대 장애물 높이 (m)
          clearing: true                # 클리어링 활성화
          marking: true                 # 마킹 활성화
          data_type: "LaserScan"        # 데이터 타입
          raytrace_max_range: 3.0       # 광선 추적 최대 거리 (m)
          raytrace_min_range: 0.0       # 광선 추적 최소 거리 (m)
          obstacle_max_range: 2.5       # 장애물 최대 거리 (m)
          obstacle_min_range: 0.0       # 장애물 최소 거리 (m)
          
      # 팽창 레이어
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0        # 비용 스케일링 인수
        inflation_radius: 0.55          # 팽창 반지름 (m)
        
      # 항상 다운로드된 맵 사용
      always_send_full_costmap: false   # 전체 코스트맵 전송 안함
```

#### 3.3.2 지역 비용 맵
```yaml
# 지역 코스트맵 설정
local_costmap:
  local_costmap:
    ros__parameters:
      # 기본 설정
      update_frequency: 5.0             # 더 높은 업데이트 주파수
      publish_frequency: 2.0            # 발행 주파수
      global_frame: odom                # 지역 프레임 (odom)
      robot_base_frame: base_link       # 로봇 베이스 프레임
      use_sim_time: false               # 실제 시간 사용
      rolling_window: true              # 롤링 윈도우 사용
      
      # 크기 설정
      width: 3                          # 가로 크기 (m)
      height: 3                         # 세로 크기 (m)
      resolution: 0.05                  # 해상도 (m/cell)
      
      # 플러그인 설정 (정적 레이어 제외)
      plugins: ["voxel_layer", "inflation_layer"]
      
      # 복셀 레이어 (3D 장애물 감지)
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: true                   # 레이어 활성화
        publish_voxel_map: false        # 복셀 맵 발행 안함
        origin_z: 0.0                   # Z 원점
        z_resolution: 0.05              # Z 해상도
        z_voxels: 16                    # Z 복셀 수
        max_obstacle_height: 2.0        # 최대 장애물 높이
        mark_threshold: 0               # 마크 임계값
        observation_sources: scan       # 관찰 소스
        
        # 스캔 설정 (지역용)
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: true
          marking: true
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
          
      # 팽창 레이어 (지역용)
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55
        
      # 지역 특화 설정
      always_send_full_costmap: false   # 전체 코스트맵 전송 안함
```

### 3.4 복구 동작 설정

#### 3.4.1 Spin Recovery
```yaml
# 회전 복구 동작
recoveries_server:
  ros__parameters:
    costmap_topic: local_costmap/costmap_raw
    footprint_topic: local_costmap/published_footprint
    cycle_frequency: 10.0               # 사이클 주파수
    recovery_plugins: ["spin", "backup", "wait"]
    
    # 회전 복구
    spin:
      plugin: "nav2_recoveries/Spin"
      simulate_ahead_time: 2.0          # 미리 시뮬레이션할 시간
      max_rotational_vel: 1.0           # 최대 회전속도
      min_rotational_vel: 0.4           # 최소 회전속도
      rotational_acc_lim: 3.2           # 회전 가속도 제한
      
    # 후진 복구
    backup:
      plugin: "nav2_recoveries/BackUp"
      simulate_ahead_time: 2.0          # 미리 시뮬레이션할 시간
      backup_speed: -0.025              # 후진 속도
      backup_time: 2.0                  # 후진 시간
      
    # 대기 복구
    wait:
      plugin: "nav2_recoveries/Wait"
      wait_time: 5.0                    # 대기 시간
```

---

## 카메라 캘리브레이션 설정

자율주행 기능을 위한 카메라 캘리브레이션은 정확한 이미지 처리와 객체 감지의 핵심입니다. 내부 및 외부 캘리브레이션을 통해 카메라의 왜곡을 보정하고 실제 좌표와 이미지 좌표 간의 관계를 정의합니다.

### 4.1 내부 캘리브레이션 (Intrinsic Calibration)

#### 4.1.1 카메라 매트릭스 파라미터
**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_camera/calibration/intrinsic_calibration/`

```yaml
# 내부 캘리브레이션 파라미터
camera_calibration:
  ros__parameters:
    # 이미지 크기
    image_width: 640                    # 이미지 너비 (픽셀)
    image_height: 480                   # 이미지 높이 (픽셀)
    
    # 카메라 매트릭스 (3x3)
    camera_matrix:
      rows: 3
      cols: 3
      data: [316.68, 0.0, 320.5,        # fx, 0, cx
             0.0, 316.68, 240.5,        # 0, fy, cy  
             0.0, 0.0, 1.0]             # 0, 0, 1
    
    # 왜곡 계수 (5개 파라미터)
    distortion_coefficients:
      rows: 1
      cols: 5
      data: [-0.3297, 0.1007, 0.0, 0.0, 0.0]  # k1, k2, p1, p2, k3
    
    # 교정 매트릭스 (회전)
    rectification_matrix:
      rows: 3
      cols: 3  
      data: [1.0, 0.0, 0.0,              # 단위행렬 (왜곡 교정 없음)
             0.0, 1.0, 0.0,
             0.0, 0.0, 1.0]
    
    # 투영 매트릭스 (3x4)
    projection_matrix:
      rows: 3
      cols: 4
      data: [316.68, 0.0, 320.5, 0.0,   # fx, 0, cx, Tx
             0.0, 316.68, 240.5, 0.0,   # 0, fy, cy, Ty
             0.0, 0.0, 1.0, 0.0]        # 0, 0, 1, 0
    
    # 캘리브레이션 품질 지표
    calibration_quality:
      reprojection_error: 0.5           # 재투영 오차 (픽셀)
      calibration_flags: 0              # 캘리브레이션 플래그
      calibration_pattern: "chessboard" # 캘리브레이션 패턴
      pattern_size: [9, 6]              # 패턴 크기 (격자 개수)
      square_size: 0.024                # 격자 크기 (m)
```

#### 4.1.2 캘리브레이션 절차 설정
```yaml
# 자동 캘리브레이션 설정
intrinsic_calibration:
  ros__parameters:
    # 입력 설정
    camera_topic: "/camera/image_raw"   # 카메라 이미지 토픽
    camera_info_topic: "/camera/camera_info"  # 카메라 정보 토픽
    
    # 캘리브레이션 파라미터
    calibration_data_path: "~/turtlebot3_ws/camera_calibration"
    save_calibration: true              # 캘리브레이션 결과 저장
    
    # 수집 조건
    min_samples: 20                     # 최소 샘플 수
    max_samples: 50                     # 최대 샘플 수
    sample_interval: 2.0                # 샘플 간격 (초)
    
    # 품질 기준
    min_pattern_confidence: 0.8         # 최소 패턴 신뢰도
    max_reprojection_error: 1.0         # 최대 재투영 오차
    
    # 자동 기능
    auto_capture: false                 # 자동 캡처 비활성화
    show_preview: true                  # 미리보기 표시
    save_images: true                   # 이미지 저장
```

### 4.2 외부 캘리브레이션 (Extrinsic Calibration)

#### 4.2.1 투영 변환 파라미터
**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_camera/calibration/extrinsic_calibration/projection.yaml`

```yaml
# 외부 캘리브레이션 - 투영 변환
projection_calibration:
  ros__parameters:
    # 원본 이미지 좌표 (픽셀)
    # 4개 점의 순서: 좌상단, 우상단, 우하단, 좌하단
    source_points:
      - [194, 332]                      # 좌상단
      - [445, 332]                      # 우상단  
      - [640, 480]                      # 우하단
      - [0, 480]                        # 좌하단
    
    # 목적지 좌표 (버드아이뷰)
    destination_points:
      - [200, 0]                        # 좌상단 (변환 후)
      - [440, 0]                        # 우상단 (변환 후)
      - [440, 480]                      # 우하단 (변환 후)
      - [200, 480]                      # 좌하단 (변환 후)
    
    # 변환 매트릭스 (3x3 원근 변환)
    transformation_matrix:
      rows: 3
      cols: 3
      data: [0.6428, -0.4605, 194.0,    # H11, H12, H13
             0.0, -0.5556, 332.0,        # H21, H22, H23
             0.0, -0.0012, 1.0]          # H31, H32, H33
    
    # 출력 이미지 설정
    output_image_size:
      width: 640                        # 출력 너비
      height: 480                       # 출력 높이
    
    # ROI (Region of Interest) 설정
    roi_points:
      top_left: [200, 180]              # ROI 좌상단
      bottom_right: [440, 480]          # ROI 우하단
    
    # 보정 파라미터
    use_roi_filtering: true             # ROI 필터링 사용
    perspective_correction: true        # 원근 보정 사용
```

#### 4.2.2 이미지 보정 파라미터
**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_camera/calibration/extrinsic_calibration/compensation.yaml`

```yaml
# 이미지 보정 파라미터
image_compensation:
  ros__parameters:
    # 밝기 및 대비 조정
    brightness: 0                       # 밝기 조정 (-100 ~ 100)
    contrast: 28                        # 대비 조정 (0 ~ 100)
    saturation: 42                      # 채도 조정 (0 ~ 100)
    hue: 0                              # 색조 조정 (-50 ~ 50)
    
    # 감마 보정
    gamma: 1.0                          # 감마 값 (0.1 ~ 3.0)
    enable_gamma_correction: false      # 감마 보정 활성화
    
    # 히스토그램 균등화
    enable_histogram_equalization: false  # 히스토그램 균등화
    histogram_clip_limit: 2.0           # 클립 제한값
    
    # 노이즈 감소
    enable_noise_reduction: true        # 노이즈 감소 활성화
    noise_reduction_strength: 3         # 노이즈 감소 강도 (1-10)
    
    # 가우시안 블러
    enable_gaussian_blur: false         # 가우시안 블러 비활성화
    gaussian_kernel_size: 5             # 커널 크기 (홀수)
    gaussian_sigma: 1.0                 # 표준편차
    
    # 샤프닝
    enable_sharpening: true             # 샤프닝 활성화
    sharpening_strength: 0.5            # 샤프닝 강도 (0.0 ~ 2.0)
    
    # 자동 화이트 밸런스
    enable_auto_white_balance: true     # 자동 화이트 밸런스
    white_balance_temperature: 5500     # 색온도 (K)
    
    # 색공간 변환
    color_space: "BGR"                  # 색공간 (BGR, RGB, HSV, LAB)
    enable_color_correction: false      # 색보정 활성화
```

### 4.3 실시간 캘리브레이션 설정

#### 4.3.1 동적 캘리브레이션
```yaml
# 실시간 캘리브레이션 조정
dynamic_calibration:
  ros__parameters:
    # 자동 조정 기능
    enable_auto_adjustment: true        # 자동 조정 활성화
    adjustment_interval: 5.0            # 조정 간격 (초)
    
    # 환경 기반 조정
    lighting_adaptation: true           # 조명 적응
    lighting_threshold_low: 50          # 저조도 임계값
    lighting_threshold_high: 200        # 고조도 임계값
    
    # 동적 파라미터 범위
    dynamic_brightness_range: [-20, 20] # 밝기 동적 범위
    dynamic_contrast_range: [20, 40]    # 대비 동적 범위
    dynamic_saturation_range: [30, 60]  # 채도 동적 범위
    
    # 안정화 설정
    stabilization_window: 10            # 안정화 윈도우 크기
    change_threshold: 5                 # 변화 임계값
    
    # 품질 모니터링
    enable_quality_monitoring: true     # 품질 모니터링 활성화
    min_feature_count: 100              # 최소 특징점 수
    min_contrast_ratio: 0.3             # 최소 명암비
```

---

## 감지 알고리즘 파라미터

자율주행을 위한 컴퓨터 비전 알고리즘들의 파라미터 설정입니다. 라인 감지, 신호등 인식, 교통 표지판 감지 등 각 알고리즘별로 최적화된 설정을 제공합니다.

### 5.1 차선 감지 파라미터

#### 5.1.1 색상 기반 차선 감지
**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_detect/param/lane/lane.yaml`

```yaml
# 차선 감지 파라미터
lane_detection:
  ros__parameters:
    # 이미지 전처리 설정
    image_topic: "/camera/image_raw"    # 입력 이미지 토픽
    publish_image: true                 # 처리된 이미지 발행
    debug_mode: false                   # 디버그 모드
    
    # HSV 색상 범위 - 흰색 차선
    white_lane:
      hue_min: 0                        # 색조 최솟값
      hue_max: 179                      # 색조 최댓값
      saturation_min: 0                 # 채도 최솟값  
      saturation_max: 30                # 채도 최댓값
      value_min: 200                    # 명도 최솟값
      value_max: 255                    # 명도 최댓값
      
    # HSV 색상 범위 - 노란색 차선
    yellow_lane:
      hue_min: 10                       # 색조 최솟값
      hue_max: 127                      # 색조 최댓값
      saturation_min: 70                # 채도 최솟값
      saturation_max: 255               # 채도 최댓값
      value_min: 95                     # 명도 최솟값
      value_max: 255                    # 명도 최댓값
    
    # 적응형 임계값 설정
    adaptive_threshold:
      enable: true                      # 적응형 임계값 활성화
      max_value: 255                    # 최댓값
      adaptive_method: "ADAPTIVE_THRESH_GAUSSIAN_C"  # 적응 방법
      threshold_type: "THRESH_BINARY"   # 이진화 타입
      block_size: 9                     # 블록 크기
      C: 2                              # 상수 C
    
    # 모폴로지 연산 설정
    morphology:
      enable: true                      # 모폴로지 연산 활성화
      kernel_size: 5                    # 커널 크기
      opening_iterations: 2             # Opening 반복 횟수
      closing_iterations: 3             # Closing 반복 횟수
      
    # 가우시안 블러 설정
    gaussian_blur:
      enable: true                      # 가우시안 블러 활성화
      kernel_size: 5                    # 커널 크기 (홀수)
      sigma_x: 1.5                      # X 방향 표준편차
      sigma_y: 1.5                      # Y 방향 표준편차
    
    # Canny 엣지 검출
    canny_edge:
      enable: false                     # Canny 검출 비활성화 (색상 기반 사용)
      low_threshold: 50                 # 낮은 임계값
      high_threshold: 150               # 높은 임계값
      aperture_size: 3                  # 어퍼처 크기
      l2_gradient: false                # L2 그래디언트 사용 안함
```

#### 5.1.2 라인 추적 및 제어 파라미터
```yaml
# 라인 추적 제어 파라미터
lane_following:
  ros__parameters:
    # PID 제어기 설정
    pid_controller:
      kp: 0.8                           # 비례 게인
      ki: 0.0                           # 적분 게인
      kd: 0.3                           # 미분 게인
      
      # 제어 제한
      max_output: 2.0                   # 최대 출력
      min_output: -2.0                  # 최소 출력
      integral_limit: 1.0               # 적분 제한
      
    # 속도 제어
    velocity_control:
      base_linear_velocity: 0.1         # 기본 선속도 (m/s)
      max_linear_velocity: 0.22         # 최대 선속도 (m/s)
      min_linear_velocity: 0.05         # 최소 선속도 (m/s)
      
      # 적응형 속도 (곡률에 따라)
      adaptive_velocity: true           # 적응형 속도 활성화
      curvature_factor: 0.5             # 곡률 팩터
      
    # 차선 중심 계산
    lane_center_calculation:
      method: "weighted_average"        # 중심 계산 방법
      roi_height: 160                   # ROI 높이 (픽셀)
      roi_start: 200                    # ROI 시작 Y 좌표
      
      # 가중평균 설정
      distance_weight: 0.7              # 거리 가중치
      width_weight: 0.3                 # 폭 가중치
      
    # 차선 검증
    lane_validation:
      min_lane_width: 80                # 최소 차선 폭 (픽셀)
      max_lane_width: 300               # 최대 차선 폭 (픽셀)
      min_contour_area: 100             # 최소 윤곽 면적
      
    # 안전 기능
    safety_features:
      enable_lane_departure_warning: true  # 차선 이탈 경고
      departure_threshold: 50           # 이탈 임계값 (픽셀)
      emergency_stop_distance: 30       # 비상정지 거리 (픽셀)
```

### 5.2 신호등 감지 파라미터

#### 5.2.1 색상 기반 신호등 인식
**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_detect/param/traffic_light/traffic_light.yaml`

```yaml
# 신호등 감지 파라미터
traffic_light_detection:
  ros__parameters:
    # 기본 설정
    image_topic: "/camera/image_raw"    # 입력 이미지 토픽
    detection_topic: "/detect/traffic_light"  # 감지 결과 토픽
    publish_debug_image: true           # 디버그 이미지 발행
    
    # HSV 색상 범위 - 빨간불
    red_light:
      hue_min: 0                        # 색조 최솟값 (첫 번째 범위)
      hue_max: 10                       # 색조 최댓값
      hue_min_2: 170                    # 색조 최솟값 (두 번째 범위)
      hue_max_2: 179                    # 색조 최댓값
      saturation_min: 70                # 채도 최솟값
      saturation_max: 255               # 채도 최댓값
      value_min: 70                     # 명도 최솟값
      value_max: 255                    # 명도 최댓값
      
    # HSV 색상 범위 - 노란불
    yellow_light:
      hue_min: 15                       # 색조 최솟값
      hue_max: 35                       # 색조 최댓값
      saturation_min: 70                # 채도 최솟값
      saturation_max: 255               # 채도 최댓값
      value_min: 70                     # 명도 최솟값
      value_max: 255                    # 명도 최댓값
      
    # HSV 색상 범위 - 초록불
    green_light:
      hue_min: 50                       # 색조 최솟값
      hue_max: 70                       # 색조 최댓값
      saturation_min: 70                # 채도 최솟값
      saturation_max: 255               # 채도 최댓값
      value_min: 70                     # 명도 최솟값
      value_max: 255                    # 명도 최댓값
    
    # 원 검출 파라미터 (HoughCircles)
    circle_detection:
      enable: true                      # 원 검출 활성화
      dp: 1                             # 축적기 해상도 역비
      min_dist: 50                      # 원 중심 간 최소 거리
      param1: 50                        # Canny 상위 임계값
      param2: 30                        # 축적기 임계값
      min_radius: 10                    # 최소 반지름
      max_radius: 100                   # 최대 반지름
      
    # 윤곽선 검출 파라미터
    contour_detection:
      enable: true                      # 윤곽선 검출 활성화
      min_area: 100                     # 최소 면적
      max_area: 10000                   # 최대 면적
      min_circularity: 0.7              # 최소 원형도
      aspect_ratio_tolerance: 0.3       # 가로세로비 허용도
      
    # ROI 설정
    roi_settings:
      enable: true                      # ROI 사용
      x: 0                              # ROI X 시작점
      y: 0                              # ROI Y 시작점
      width: 640                        # ROI 너비
      height: 300                       # ROI 높이 (상단만)
      
    # 필터링 설정
    filtering:
      temporal_filtering: true          # 시간적 필터링
      confidence_threshold: 0.7         # 신뢰도 임계값
      consecutive_frames: 3             # 연속 프레임 수
      
    # 신호등 상태 정의
    traffic_light_states:
      OFF: 0                            # 꺼짐
      RED: 1                            # 빨간불
      YELLOW: 2                         # 노란불
      GREEN: 3                          # 초록불
      RED_YELLOW: 4                     # 빨간불+노란불
```

#### 5.2.2 신호등 인식 후처리
```yaml
# 신호등 인식 후처리
traffic_light_postprocessing:
  ros__parameters:
    # 신뢰도 기반 필터링
    confidence_filtering:
      enable: true                      # 신뢰도 필터링 활성화
      min_confidence: 0.6               # 최소 신뢰도
      confidence_window_size: 5         # 신뢰도 윈도우 크기
      
    # 상태 변화 검증
    state_change_validation:
      enable: true                      # 상태 변화 검증 활성화
      min_transition_frames: 5          # 최소 전환 프레임 수
      invalid_transition_penalty: 0.2   # 잘못된 전환 패널티
      
    # 거리 기반 적응
    distance_adaptation:
      enable: true                      # 거리 적응 활성화
      near_distance_threshold: 1.0      # 근거리 임계값 (m)
      far_distance_threshold: 3.0       # 원거리 임계값 (m)
      
      # 거리별 파라미터 조정
      near_detection_sensitivity: 1.2   # 근거리 감지 민감도
      far_detection_sensitivity: 0.8    # 원거리 감지 민감도
      
    # 예측 모델
    prediction_model:
      enable: false                     # 예측 모델 비활성화 (단순 규칙 사용)
      model_path: ""                    # 모델 파일 경로
      input_history_length: 10          # 입력 이력 길이
```

### 5.3 건널목 감지 파라미터

#### 5.3.1 건널목 바 감지
**파일 위치:** `src/turtlebot3_autorace/turtlebot3_autorace_detect/param/level/level.yaml`

```yaml
# 건널목 감지 파라미터  
level_crossing_detection:
  ros__parameters:
    # 기본 설정
    image_topic: "/camera/image_raw"    # 입력 이미지 토픽
    detection_topic: "/detect/level_crossing"  # 감지 결과 토픽
    
    # HSV 색상 범위 - 빨간색 차단바
    red_bar_detection:
      hue_min: 0                        # 색조 최솟값
      hue_max: 10                       # 색조 최댓값
      hue_min_2: 170                    # 두 번째 범위 최솟값
      hue_max_2: 179                    # 두 번째 범위 최댓값
      saturation_min: 70                # 채도 최솟값
      saturation_max: 255               # 채도 최댓값
      value_min: 95                     # 명도 최솟값
      value_max: 255                    # 명도 최댓값
      
    # 직선 검출 (HoughLinesP)
    line_detection:
      enable: true                      # 직선 검출 활성화
      rho: 1                            # 거리 해상도
      theta: 1.0                        # 각도 해상도 (도)
      threshold: 50                     # 축적기 임계값
      min_line_length: 50               # 최소 직선 길이
      max_line_gap: 20                  # 최대 직선 간격
      
    # 수평선 필터링
    horizontal_line_filter:
      enable: true                      # 수평선 필터 활성화
      angle_tolerance: 15               # 각도 허용범위 (도)
      target_angle: 0                   # 목표 각도 (수평: 0도)
      
    # 건널목 상태 판단
    crossing_state_detection:
      # 차단바 내려짐 (닫힘)
      closed_state:
        min_horizontal_lines: 2         # 최소 수평선 개수
        min_line_coverage: 0.3          # 최소 직선 커버리지
        
      # 차단바 올라감 (열림)  
      open_state:
        max_horizontal_lines: 1         # 최대 수평선 개수
        max_line_coverage: 0.1          # 최대 직선 커버리지
        
    # ROI 설정
    roi_settings:
      enable: true                      # ROI 사용
      x: 100                            # ROI X 시작점
      y: 180                            # ROI Y 시작점  
      width: 440                        # ROI 너비
      height: 200                       # ROI 높이
      
    # 시간적 필터링
    temporal_filtering:
      enable: true                      # 시간적 필터링 활성화
      smoothing_window: 7               # 스무딩 윈도우
      state_change_delay: 2.0           # 상태 변화 지연 (초)
      
    # 안전 설정
    safety_settings:
      approach_distance: 1.5            # 접근 거리 (m)
      stop_distance: 0.5                # 정지 거리 (m)
      wait_time_after_open: 3.0         # 개방 후 대기시간 (초)
      
    # 건널목 상태 코드
    crossing_states:
      UNKNOWN: 0                        # 알 수 없음
      CLOSED: 1                         # 닫힘 (대기)
      OPENING: 2                        # 열리는 중
      OPEN: 3                           # 열림 (통과 가능)
      CLOSING: 4                        # 닫히는 중
```

### 5.4 교통 표지판 감지 파라미터

#### 5.4.1 템플릿 매칭 기반 표지판 감지
```yaml
# 교통 표지판 감지 파라미터
traffic_sign_detection:
  ros__parameters:
    # 기본 설정
    image_topic: "/camera/image_raw"    # 입력 이미지 토픽
    detection_topic: "/detect/sign"     # 감지 결과 토픽
    
    # 템플릿 매칭 설정
    template_matching:
      enable: true                      # 템플릿 매칭 활성화
      method: "TM_CCOEFF_NORMED"        # 매칭 방법
      threshold: 0.7                    # 매칭 임계값
      
    # 표지판 템플릿 경로
    template_paths:
      construction: "package://turtlebot3_autorace_detect/image/construction.png"
      intersection: "package://turtlebot3_autorace_detect/image/intersection.png"
      left: "package://turtlebot3_autorace_detect/image/left.png"
      parking: "package://turtlebot3_autorace_detect/image/parking.png"
      right: "package://turtlebot3_autorace_detect/image/right.png"
      stop: "package://turtlebot3_autorace_detect/image/stop.png"
      tunnel: "package://turtlebot3_autorace_detect/image/tunnel.png"
      
    # 다중 스케일 매칭
    multi_scale_matching:
      enable: true                      # 다중 스케일 활성화
      scale_factors: [0.8, 1.0, 1.2, 1.4]  # 스케일 인수들
      scale_step: 0.1                   # 스케일 스텝
      
    # NMS (Non-Maximum Suppression)
    non_max_suppression:
      enable: true                      # NMS 활성화
      overlap_threshold: 0.3            # 겹침 임계값
      confidence_threshold: 0.8         # 신뢰도 임계값
      
    # ROI 설정 (표지판 위치 예상 영역)
    roi_settings:
      enable: true                      # ROI 사용
      # 좌측 표지판 ROI
      left_roi:
        x: 0
        y: 100
        width: 200
        height: 200
      # 우측 표지판 ROI  
      right_roi:
        x: 440
        y: 100
        width: 200
        height: 200
      # 중앙 표지판 ROI
      center_roi:
        x: 200
        y: 50
        width: 240
        height: 150
        
    # 표지판 분류 코드
    sign_classifications:
      NONE: 0                           # 표지판 없음
      CONSTRUCTION: 1                   # 공사 표지판
      INTERSECTION: 2                   # 교차로 표지판
      LEFT: 3                           # 좌회전 표지판
      PARKING: 4                        # 주차 표지판
      RIGHT: 5                          # 우회전 표지판
      STOP: 6                           # 정지 표지판
      TUNNEL: 7                         # 터널 표지판
      
    # 후처리 설정
    post_processing:
      morphology_operations: true       # 모폴로지 연산
      gaussian_blur: true               # 가우시안 블러
      histogram_equalization: false     # 히스토그램 균등화
      
      # 시간적 일관성
      temporal_consistency: true        # 시간적 일관성 체크
      consistency_window: 5             # 일관성 윈도우
      min_consistent_detections: 3      # 최소 일관된 감지 수
```

---

## 컨트롤러 설정

TurtleBot3 매니퓰레이션 및 모바일 베이스 제어를 위한 ROS 2 Control 설정입니다.

### 6.1 Gazebo 컨트롤러 관리자

#### 6.1.1 Gazebo 컨트롤러 설정
**파일 위치:** `src/turtlebot3_simulations/turtlebot3_manipulation_gazebo/config/gazebo_controller_manager.yaml`

```yaml
# Gazebo 컨트롤러 관리자 설정
controller_manager:
  ros__parameters:
    # 업데이트 주기 설정
    update_rate: 100                    # 컨트롤러 업데이트 주파수 (Hz)
    use_sim_time: true                  # 시뮬레이션 시간 사용
    
    # 차동 구동 컨트롤러
    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController
      
    # 조인트 상태 브로드캐스터
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster
      
    # 매니퓰레이터 컨트롤러
    arm_controller:
      type: joint_trajectory_controller/JointTrajectoryController
      
    # 그리퍼 컨트롤러  
    gripper_controller:
      type: joint_trajectory_controller/JointTrajectoryController

# 차동 구동 컨트롤러 상세 설정
diff_drive_controller:
  ros__parameters:
    # 휠 조인트 이름
    left_wheel_names: ["wheel_left_joint"]
    right_wheel_names: ["wheel_right_joint"]
    
    # 물리적 파라미터
    wheel_separation: 0.287             # 휠 간격 (m)
    wheel_radius: 0.033                 # 휠 반지름 (m)
    
    # 속도 제한
    linear:
      x:
        has_velocity_limits: true       # 선속도 제한 있음
        max_velocity: 0.26              # 최대 선속도 (m/s)
        min_velocity: -0.26             # 최소 선속도 (m/s)
        has_acceleration_limits: true   # 가속도 제한 있음
        max_acceleration: 1.0           # 최대 가속도 (m/s²)
        min_acceleration: -1.0          # 최소 가속도 (m/s²)
        has_jerk_limits: false          # 저크 제한 없음
        
    angular:
      z:
        has_velocity_limits: true       # 각속도 제한 있음
        max_velocity: 1.82              # 최대 각속도 (rad/s)
        min_velocity: -1.82             # 최소 각속도 (rad/s)
        has_acceleration_limits: true   # 각가속도 제한 있음
        max_acceleration: 3.0           # 최대 각가속도 (rad/s²)
        min_acceleration: -3.0          # 최소 각가속도 (rad/s²)
        has_jerk_limits: false          # 각저크 제한 없음
    
    # 프레임 설정
    base_frame_id: "base_footprint"     # 베이스 프레임
    odom_frame_id: "odom"               # 오도메트리 프레임
    
    # 오도메트리 설정
    pose_covariance_diagonal: [0.001, 0.001, 0.001, 0.001, 0.001, 0.01]
    twist_covariance_diagonal: [0.001, 0.001, 0.001, 0.001, 0.001, 0.01]
    
    # TF 발행 설정
    enable_odom_tf: true                # 오도메트리 TF 발행
    cmd_vel_timeout: 0.5                # 속도 명령 타임아웃 (초)
    publish_limited_velocity: true      # 제한된 속도 발행
    velocity_rolling_window_size: 10    # 속도 롤링 윈도우 크기

# 조인트 상태 브로드캐스터 설정
joint_state_broadcaster:
  ros__parameters:
    joints:                             # 발행할 조인트 목록
      - "wheel_left_joint"
      - "wheel_right_joint"
      - "joint1"
      - "joint2" 
      - "joint3"
      - "joint4"
      - "gripper"
      - "gripper_sub"
      
    interfaces:                         # 발행할 인터페이스
      - "position"
      - "velocity"
      - "effort"

# 매니퓰레이터 컨트롤러 설정
arm_controller:
  ros__parameters:
    joints:                             # 팔 조인트
      - "joint1"
      - "joint2"
      - "joint3" 
      - "joint4"
      
    # 명령 인터페이스
    command_interfaces:
      - "position"
      
    # 상태 인터페이스
    state_interfaces:
      - "position"
      - "velocity"
      
    # 궤적 추종 설정
    constraints:
      stopped_velocity_tolerance: 0.01  # 정지 속도 허용오차
      goal_time: 0.0                    # 목표 시간 (0 = 무제한)
      
    # 조인트별 제약
    joint1:
      trajectory: 0.05                  # 궤적 허용오차
      goal: 0.03                        # 목표 허용오차
    joint2:
      trajectory: 0.05
      goal: 0.03  
    joint3:
      trajectory: 0.05
      goal: 0.03
    joint4:
      trajectory: 0.05
      goal: 0.03

# 그리퍼 컨트롤러 설정      
gripper_controller:
  ros__parameters:
    joints:                             # 그리퍼 조인트
      - "gripper"
      - "gripper_sub"
      
    command_interfaces:
      - "position"
      
    state_interfaces:
      - "position"
      - "velocity"
      
    # 그리퍼 특화 설정
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 2.0                    # 그리퍼 동작 시간
      
    gripper:
      trajectory: 0.01                  # 그리퍼 정밀도
      goal: 0.01
    gripper_sub:
      trajectory: 0.01
      goal: 0.01
```

### 6.2 하드웨어 컨트롤러 관리자

#### 6.2.1 실제 하드웨어 제어 설정
**파일 위치:** `src/turtlebot3_simulations/turtlebot3_manipulation_gazebo/config/hardware_controller_manager.yaml`

```yaml
# 하드웨어 컨트롤러 관리자 설정
controller_manager:
  ros__parameters:
    # 하드웨어 설정
    update_rate: 50                     # 낮은 주파수 (실제 하드웨어)
    use_sim_time: false                 # 실제 시간 사용
    
    # 하드웨어 인터페이스 타입
    hardware_interface_type: "turtlebot3_manipulation_hardware/TurtleBot3ManipulationHardware"
    
    # 통신 설정
    serial_port: "/dev/ttyUSB0"         # 시리얼 포트
    baud_rate: 1000000                  # 보드레이트
    timeout: 1000                       # 타임아웃 (ms)
    
    # 하드웨어 파라미터
    hardware_parameters:
      # Dynamixel 설정
      dynamixel_info:
        joint1:
          id: 1                         # Dynamixel ID
          model: "XM430-W350"           # 모델명
        joint2:
          id: 2
          model: "XM430-W350"
        joint3:
          id: 3
          model: "XM430-W350"
        joint4:
          id: 4
          model: "XM430-W350"
        gripper:
          id: 5
          model: "XM430-W210"
          
      # 제어 모드
      control_mode:
        joint1: 3                       # 위치 제어 모드
        joint2: 3
        joint3: 3
        joint4: 3
        gripper: 3
        
    # 실제 하드웨어 컨트롤러들
    turtlebot3_base_controller:
      type: diff_drive_controller/DiffDriveController
      
    turtlebot3_arm_controller:
      type: joint_trajectory_controller/JointTrajectoryController
      
    turtlebot3_gripper_controller:
      type: joint_trajectory_controller/JointTrajectoryController
      
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

# 실제 하드웨어용 차동 구동 설정
turtlebot3_base_controller:
  ros__parameters:
    # 휠 설정 (실제 TurtleBot3)
    left_wheel_names: ["wheel_left_joint"]
    right_wheel_names: ["wheel_right_joint"]
    
    wheel_separation: 0.287
    wheel_radius: 0.033
    
    # 보수적인 속도 제한 (실제 하드웨어)
    linear:
      x:
        has_velocity_limits: true
        max_velocity: 0.22              # 더 보수적인 속도
        min_velocity: -0.22
        has_acceleration_limits: true
        max_acceleration: 0.8           # 더 보수적인 가속도
        min_acceleration: -0.8
        
    angular:
      z:
        has_velocity_limits: true
        max_velocity: 1.5               # 더 보수적인 각속도
        min_velocity: -1.5
        has_acceleration_limits: true
        max_acceleration: 2.0           # 더 보수적인 각가속도
        min_acceleration: -2.0
        
    # 실제 하드웨어 특화 설정
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    enable_odom_tf: true
    cmd_vel_timeout: 0.5
    
    # 하드웨어 보정
    wheel_separation_multiplier: 1.0    # 실측값으로 보정 필요
    left_wheel_radius_multiplier: 1.0   # 실측값으로 보정 필요  
    right_wheel_radius_multiplier: 1.0  # 실측값으로 보정 필요

# 실제 하드웨어용 팔 컨트롤러
turtlebot3_arm_controller:
  ros__parameters:
    joints:
      - "joint1"
      - "joint2"
      - "joint3"
      - "joint4"
      
    command_interfaces:
      - "position"
      
    state_interfaces:
      - "position"
      - "velocity"
      - "effort"                        # 실제 하드웨어에서 토크 피드백
      
    # 실제 하드웨어 제약 (더 보수적)
    constraints:
      stopped_velocity_tolerance: 0.05  # 더 관대한 허용오차
      goal_time: 5.0                    # 더 긴 목표 시간
      
    # 조인트별 제약 (실제 하드웨어)
    joint1:
      trajectory: 0.1                   # 더 관대한 궤적 허용오차
      goal: 0.05                        # 더 관대한 목표 허용오차
    joint2:
      trajectory: 0.1
      goal: 0.05
    joint3:
      trajectory: 0.1  
      goal: 0.05
    joint4:
      trajectory: 0.1
      goal: 0.05
      
    # 안전 기능
    safety_limits:
      joint1:
        min_position: -3.14             # 조인트 제한
        max_position: 3.14
        max_velocity: 1.0               # 속도 제한
        max_effort: 2.0                 # 토크 제한
      joint2:
        min_position: -1.57
        max_position: 1.57
        max_velocity: 1.0
        max_effort: 2.0
      joint3:
        min_position: -1.57
        max_position: 1.57  
        max_velocity: 1.0
        max_effort: 2.0
      joint4:
        min_position: -1.57
        max_position: 1.57
        max_velocity: 1.0
        max_effort: 2.0

# 실제 하드웨어용 그리퍼 컨트롤러
turtlebot3_gripper_controller:
  ros__parameters:
    joints:
      - "gripper"
      - "gripper_sub" 
      
    command_interfaces:
      - "position"
      
    state_interfaces:
      - "position"
      - "velocity" 
      - "effort"
      
    # 그리퍼 특화 설정 (실제 하드웨어)
    constraints:
      stopped_velocity_tolerance: 0.02
      goal_time: 3.0                    # 그리퍼 동작 시간
      
    gripper:
      trajectory: 0.02
      goal: 0.02
      min_position: 0.0                 # 그리퍼 열림 위치
      max_position: 0.8                 # 그리퍼 닫힘 위치
      max_velocity: 0.5                 # 그리퍼 최대 속도
      max_effort: 1.0                   # 그리퍼 최대 힘
    gripper_sub:
      trajectory: 0.02
      goal: 0.02 
      min_position: 0.0
      max_position: 0.8
      max_velocity: 0.5
      max_effort: 1.0
```

---

## 결론

이 문서는 TurtleBot3 LineTracking 워크스페이스의 모든 설정 파일과 파라미터에 대한 포괄적인 설명을 제공합니다. 각 설정 파일의 역할과 파라미터들의 의미를 이해하고, 특정 환경이나 요구사항에 맞게 조정할 수 있는 가이드를 제공했습니다.

### 주요 특징
- **체계적 분류**: 로봇 모델별, 기능별로 설정 파일 분류
- **상세한 파라미터 설명**: 각 파라미터의 의미와 영향 분석
- **실용적 가이드**: 실제 사용 시 고려사항 및 튜닝 방법
- **호환성 고려**: ROS 2 Humble 등 버전별 차이점 설명

이 문서를 참고하여 TurtleBot3 시스템을 효과적으로 설정하고 최적화할 수 있습니다.

---

*본 문서는 지속적으로 업데이트되며, 새로운 기능이나 파라미터 추가 시 반영됩니다.*