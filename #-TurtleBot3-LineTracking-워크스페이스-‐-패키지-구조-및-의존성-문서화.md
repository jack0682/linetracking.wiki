# TurtleBot3 LineTracking 워크스페이스 - 패키지 구조 및 의존성 문서화

> **버전:** 1.0.0  
> **최종 업데이트:** 2025-08-25  
> **워크스페이스 경로:** `/Users/ojaehong/turtlebot3_ws/linetracking`  
> **ROS 배포판:** ROS 2 (Humble/Iron 호환)

## 목차
1. [워크스페이스 개요](#워크스페이스-개요)
2. [패키지 아키텍처](#패키지-아키텍처)
3. [DynamixelSDK 패키지 그룹](#dynamixelsdk-패키지-그룹)
4. [TurtleBot3 핵심 패키지 그룹](#turtlebot3-핵심-패키지-그룹)
5. [Autorace 패키지 그룹](#autorace-패키지-그룹)
6. [시뮬레이션 패키지 그룹](#시뮬레이션-패키지-그룹)
7. [메시지 및 인터페이스 패키지](#메시지-및-인터페이스-패키지)
8. [의존성 분석](#의존성-분석)
9. [빌드 순서 및 의존성](#빌드-순서-및-의존성)
10. [패키지 상호작용 매트릭스](#패키지-상호작용-매트릭스)

---

## 워크스페이스 개요

TurtleBot3 LineTracking 워크스페이스는 자율 라인 추종 및 레이싱 애플리케이션을 위한 포괄적인 ROS 2 개발 환경입니다. 워크스페이스는 **5개의 주요 패키지 그룹**으로 구성된 **22개의 개별 패키지**를 포함하여 하드웨어 제어, 시뮬레이션, 컴퓨터 비전, 자율 네비게이션을 위한 완전한 생태계를 제공합니다.

### 워크스페이스 통계
- **총 패키지 수:** 22개
- **C++ 소스 파일:** 58개
- **Python 소스 파일:** 89개 이상
- **런치 파일:** 33개
- **설정 파일:** 27개 이상의 YAML 파일
- **URDF/Xacro 모델:** 16개
- **Gazebo 월드 파일:** 10개
- **메시지 정의:** 4개
- **서비스 정의:** 4개
- **액션 정의:** 1개

### 디렉토리 구조
```
linetracking/
├── package.xml                    # 워크스페이스 메타패키지
├── config/
│   └── fastrtps_profile.xml      # DDS 설정
└── src/
    ├── DynamixelSDK/              # 모터 제어 SDK
    ├── turtlebot3/                # 핵심 로봇 패키지
    ├── turtlebot3_autorace/       # 레이싱 및 비전 패키지
    ├── turtlebot3_msgs/           # 메시지 인터페이스
    └── turtlebot3_simulations/    # 시뮬레이션 패키지
```

---

## 패키지 아키텍처

### 계층적 패키지 구조

워크스페이스는 각 주요 구성 요소가 논리적 그룹으로 구성된 **계층적 메타패키지 구조**를 따릅니다:

```mermaid
graph TD
    A[linetracking - 루트 워크스페이스] --> B[DynamixelSDK 그룹]
    A --> C[TurtleBot3 핵심 그룹]
    A --> D[Autorace 그룹]
    A --> E[시뮬레이션 그룹]
    A --> F[메시지 그룹]
    
    B --> B1[dynamixel_sdk]
    B --> B2[dynamixel_sdk_custom_interfaces]
    B --> B3[dynamixel_sdk_examples]
    
    C --> C1[turtlebot3]
    C --> C2[turtlebot3_bringup]
    C --> C3[turtlebot3_cartographer]
    C --> C4[turtlebot3_description]
    C --> C5[turtlebot3_example]
    C --> C6[turtlebot3_navigation2]
    C --> C7[turtlebot3_node]
    C --> C8[turtlebot3_teleop]
    
    D --> D1[turtlebot3_autorace]
    D --> D2[turtlebot3_autorace_camera]
    D --> D3[turtlebot3_autorace_detect]
    D --> D4[turtlebot3_autorace_mission]
    
    E --> E1[turtlebot3_simulations]
    E --> E2[turtlebot3_fake_node]
    E --> E3[turtlebot3_gazebo]
    E --> E4[turtlebot3_manipulation_gazebo]
    
    F --> F1[turtlebot3_msgs]
```

### 패키지 분류

| 패키지 타입 | 개수 | 설명 | 예시 |
|------------|------|------|------|
| **메타 패키지** | 4 | 구조적 컨테이너 | `turtlebot3`, `turtlebot3_autorace` |
| **하드웨어 인터페이스** | 4 | 직접 하드웨어 통신 | `turtlebot3_node`, `dynamixel_sdk` |
| **시뮬레이션** | 3 | 가상 환경 지원 | `turtlebot3_gazebo`, `turtlebot3_fake_node` |
| **알고리즘/비전** | 5 | 컴퓨터 비전 및 AI | `turtlebot3_autorace_detect`, `cartographer` |
| **설정/런치** | 3 | 시스템 설정 | `turtlebot3_bringup`, `turtlebot3_description` |
| **인터페이스/메시지** | 2 | 통신 프로토콜 | `turtlebot3_msgs`, `dynamixel_sdk_custom_interfaces` |
| **예제/도구** | 1 | 개발 유틸리티 | `turtlebot3_example`, `dynamixel_sdk_examples` |

---

## DynamixelSDK 패키지 그룹

DynamixelSDK는 TurtleBot3 로봇의 기본 모터 제어 기능을 제공합니다. 이 패키지 그룹은 Dynamixel 액추에이터와의 모든 저수준 통신을 처리합니다.

### 패키지: `dynamixel_sdk`
**위치:** `src/DynamixelSDK/ros/dynamixel_sdk/`  
**타입:** 하드웨어 인터페이스 라이브러리  
**언어:** C++ 및 Python  

#### 목적
Protocol 1.0 및 2.0을 사용하여 Dynamixel 모터와 통신하는 핵심 SDK입니다. 크로스 플랫폼 시리얼 통신 및 고수준 모터 제어 API를 제공합니다.

#### 주요 구성 요소

##### C++ 구현
```
src/dynamixel_sdk/
├── group_bulk_read.cpp          # 벌크 읽기 작업
├── group_bulk_write.cpp         # 벌크 쓰기 작업  
├── group_fast_bulk_read.cpp     # 최적화된 벌크 작업
├── group_fast_sync_read.cpp     # 고속 동기 읽기
├── group_handler.cpp            # 그룹 작업 기본 클래스
├── group_sync_read.cpp          # 동기 읽기 작업
├── group_sync_write.cpp         # 동기 쓰기 작업
├── packet_handler.cpp           # 프로토콜 패킷 처리
├── port_handler.cpp             # 시리얼 포트 추상화
├── port_handler_arduino.cpp     # Arduino 플랫폼 지원
├── port_handler_linux.cpp       # Linux 플랫폼 지원
├── port_handler_mac.cpp         # macOS 플랫폼 지원
├── port_handler_windows.cpp     # Windows 플랫폼 지원
├── protocol1_packet_handler.cpp # Protocol 1.0 구현
└── protocol2_packet_handler.cpp # Protocol 2.0 구현
```

##### Python 구현
```
src/dynamixel_sdk/
├── __init__.py                  # 패키지 초기화
├── group_bulk_read.py           # Python 벌크 읽기 래퍼
├── group_bulk_write.py          # Python 벌크 쓰기 래퍼
├── group_sync_read.py           # Python 동기 읽기 래퍼
├── group_sync_write.py          # Python 동기 쓰기 래퍼
├── packet_handler.py            # Python 패킷 핸들러
├── port_handler.py              # Python 포트 핸들러
├── protocol1_packet_handler.py  # Python Protocol 1.0
├── protocol2_packet_handler.py  # Python Protocol 2.0
└── robotis_def.py               # 상수 및 정의
```

#### 클래스 계층구조
```cpp
// 핵심 아키텍처
PortHandler (추상 기본 클래스)
├── PortHandlerLinux
├── PortHandlerMac
├── PortHandlerWindows
└── PortHandlerArduino

PacketHandler (추상 기본 클래스)
├── Protocol1PacketHandler
└── Protocol2PacketHandler

GroupHandler (추상 기본 클래스)
├── GroupSyncRead
├── GroupSyncWrite
├── GroupBulkRead
├── GroupBulkWrite
├── GroupFastSyncRead
└── GroupFastBulkRead
```

#### 의존성
- **시스템:** `libpthread`, `librt` (Linux)
- **ROS 2:** `rclcpp`, `std_msgs`
- **빌드:** `ament_cmake`, `ament_cmake_python`

---

### 패키지: `dynamixel_sdk_custom_interfaces`
**위치:** `src/DynamixelSDK/ros/dynamixel_sdk_custom_interfaces/`  
**타입:** 인터페이스 정의  
**언어:** 인터페이스 정의 언어 (IDL)  

#### 목적
DynamixelSDK 작업을 위한 사용자 정의 ROS 2 인터페이스를 정의하여 모터 제어를 위한 표준화된 메시지 및 서비스 타입을 제공합니다.

#### 인터페이스 정의

##### 메시지
```idl
// SetPosition.msg - 모터 위치 제어
int32 id
int32 position
```

##### 서비스
```idl
// GetPosition.srv - 위치 쿼리 서비스
int32 id
---
int32 position
```

#### 생성된 인터페이스
- **C++ 헤더:** 빌드 디렉토리에서 자동 생성
- **Python 모듈:** 빌드 디렉토리에서 자동 생성
- **타입 지원:** 자동 직렬화/역직렬화

#### 의존성
- **ROS 2:** `rosidl_default_generators`, `rosidl_default_runtime`
- **빌드:** `ament_cmake`

---

### 패키지: `dynamixel_sdk_examples`
**위치:** `src/DynamixelSDK/ros/dynamixel_sdk_examples/`  
**타입:** 예제/튜토리얼  
**언어:** C++ 및 Python  

#### 목적
ROS 2 환경에서 DynamixelSDK의 올바른 사용법을 보여주는 포괄적인 예제를 제공합니다.

#### 예제 프로그램

##### C++ 예제
```cpp
src/
└── read_write_node.cpp          # 기본 읽기/쓰기 작업
```

##### Python 예제
```python
src/
└── read_write_node.py           # Python 동등 예제
```

#### 의존성
- **패키지:** `dynamixel_sdk`, `dynamixel_sdk_custom_interfaces`
- **ROS 2:** `rclcpp`, `rclpy`

---

## TurtleBot3 핵심 패키지 그룹

TurtleBot3 핵심 패키지 그룹은 TurtleBot3 하드웨어 운영 및 기본 로봇 기능 제공을 위한 필수 패키지들을 포함합니다. 이 그룹은 하드웨어 추상화, 로봇 기술, 네비게이션, 기본 운영 모드를 포함합니다.

### 패키지: `turtlebot3` (메타패키지)
**위치:** `src/turtlebot3/turtlebot3/`  
**타입:** 메타 패키지  
**언어:** 패키지 정의만  

#### 목적
모든 핵심 TurtleBot3 기능에 대한 단일 설치 대상을 제공하는 조직적 메타패키지입니다. 소스 코드는 포함하지 않지만 전체 TurtleBot3 생태계에 대한 의존성을 정의합니다.

#### 패키지 의존성
```xml
<depend>turtlebot3_bringup</depend>
<depend>turtlebot3_cartographer</depend>
<depend>turtlebot3_description</depend>
<depend>turtlebot3_example</depend>
<depend>turtlebot3_navigation2</depend>
<depend>turtlebot3_node</depend>
<depend>turtlebot3_teleop</depend>
```

---

### 패키지: `turtlebot3_node`
**위치:** `src/turtlebot3/turtlebot3_node/`  
**타입:** 하드웨어 인터페이스  
**언어:** C++  

#### 목적
TurtleBot3 하드웨어와 직접 통신을 제공하는 핵심 하드웨어 인터페이스 노드입니다. DynamixelSDK를 사용하여 메인 로봇 제어 루프, 센서 통합, 모터 제어를 구현합니다.

#### 주요 구성 요소

##### 메인 클래스
```cpp
namespace robotis::turtlebot3 {
    class TurtleBot3 : public rclcpp::Node {
        // 메인 로봇 하드웨어 인터페이스 클래스
    };
    
    class DiffDriveController {
        // 차동 구동 운동학 컨트롤러
    };
    
    class DynamixelSDKWrapper {
        // DynamixelSDK를 위한 고수준 래퍼
    };
    
    class Odometry {
        // 휠 오도메트리 계산
    };
}
```

##### 소스 파일 구조
```
src/
├── turtlebot3.cpp                   # 메인 로봇 클래스
├── node_main.cpp                    # ROS 2 노드 진입점
├── diff_drive_controller.cpp        # 차동 구동 제어
├── dynamixel_sdk_wrapper.cpp        # Dynamixel 하드웨어 인터페이스
├── odometry.cpp                     # 오도메트리 계산
├── devices/
│   ├── motor_power.cpp              # 모터 파워 관리
│   ├── reset.cpp                    # 시스템 리셋 기능
│   └── sound.cpp                    # 오디오/부저 제어
└── sensors/
    ├── battery_state.cpp            # 배터리 모니터링
    ├── imu.cpp                      # IMU 센서 인터페이스
    ├── joint_state.cpp              # 조인트 상태 발행
    └── sensor_state.cpp             # 센서 상태 집계
```

##### 헤더 파일 구조
```
include/turtlebot3_node/
├── turtlebot3.hpp                   # 메인 로봇 클래스 헤더
├── diff_drive_controller.hpp        # 드라이브 컨트롤러 헤더
├── dynamixel_sdk_wrapper.hpp        # 하드웨어 래퍼 헤더
├── odometry.hpp                     # 오도메트리 계산 헤더
├── devices/
│   ├── motor_power.hpp              # 모터 파워 관리
│   ├── reset.hpp                    # 리셋 기능
│   └── sound.hpp                    # 사운드 제어
└── sensors/
    ├── battery_state.hpp            # 배터리 모니터링
    ├── imu.hpp                      # IMU 인터페이스
    ├── joint_state.hpp              # 조인트 상태 처리
    └── sensor_state.hpp             # 센서 집계
```

#### 로봇 하드웨어 아키텍처

TurtleBot3 노드는 다음 구성 요소를 포함하는 모듈식 하드웨어 추상화를 구현합니다:

##### 모터 시스템
- **좌/우 Dynamixel 모터:** XM430-W210-T (Waffle/Waffle Pi 기본)
- **모터 컨트롤러:** XL430-W250-T (Burger 모델용)
- **통신:** TTL 시리얼, Protocol 2.0
- **제어 모드:** 위치 피드백을 포함한 속도 제어

##### 센서 시스템
```cpp
// turtlebot3.cpp:25-40에서 통합된 핵심 센서
void TurtleBot3::TurtleBot3(const std::string & usb_port) {
    // 하드웨어 초기화 시퀀스
    init_dynamixel_sdk_wrapper(usb_port);  // 라인 31
    check_device_status();                 // 라인 32
    
    add_motors();    // 라인 34 - 모터 컨트롤러 초기화
    add_wheels();    // 라인 35 - 휠 파라미터 설정
    add_sensors();   // 라인 36 - 센서 스위트 구성
    add_devices();   // 라인 37 - 보조 장치 초기화
    
    run();          // 라인 39 - 메인 제어 루프 시작
}
```

##### 센서 스위트 구성
- **IMU:** 9-DOF (자이로스코프, 가속도계, 자력계)
- **휠 엔코더:** Dynamixel 내장 엔코더
- **배터리 모니터:** LiPo 배터리 전압 모니터링
- **절벽 센서:** (모델 의존적)
- **조도 센서:** 주변 광도 감지
- **사운드:** 피에조 부저

#### 발행 토픽
```yaml
/cmd_vel:                    # geometry_msgs/Twist - 속도 명령
/odom:                       # nav_msgs/Odometry - 휠 오도메트리
/joint_states:              # sensor_msgs/JointState - 모터 위치
/battery_state:             # sensor_msgs/BatteryState - 배터리 상태
/imu:                       # sensor_msgs/Imu - IMU 측정값
/sensor_state:              # turtlebot3_msgs/SensorState - 집계된 센서
/magnetic_field:            # sensor_msgs/MagneticField - 자력계
/tf:                        # tf2_msgs/TFMessage - 변환 트리
```

#### 구독 토픽
```yaml
/cmd_vel:                   # geometry_msgs/Twist - 모터 속도 제어
/sound:                     # turtlebot3_msgs/Sound - 오디오 명령
/motor_power:               # std_msgs/Bool - 모터 활성화/비활성화
/reset:                     # std_msgs/Empty - 시스템 리셋
```

#### 설정 파라미터
패키지는 서로 다른 구성을 가진 세 가지 로봇 모델을 지원합니다:

##### 파라미터 파일
```
param/
├── burger.yaml              # TurtleBot3 Burger 설정
├── waffle.yaml              # TurtleBot3 Waffle 설정
└── waffle_pi.yaml           # TurtleBot3 Waffle Pi 설정
```

#### 의존성
- **하드웨어:** `dynamixel_sdk`
- **메시지:** `turtlebot3_msgs`, `sensor_msgs`, `geometry_msgs`, `nav_msgs`
- **ROS 2:** `rclcpp`, `tf2`, `tf2_ros`
- **시스템:** 실시간 기능, 시리얼 포트 액세스

---

### 패키지: `turtlebot3_bringup`
**위치:** `src/turtlebot3/turtlebot3_bringup/`  
**타입:** 런치 설정  
**언어:** Python (런치 파일)  

#### 목적
TurtleBot3 하드웨어 및 핵심 소프트웨어 스택을 시작하기 위한 표준화된 런치 설정을 제공합니다. 로봇 모델 선택, 파라미터 로딩, 노드 오케스트레이션을 처리합니다.

#### 런치 파일

##### 주요 런치 파일
```python
launch/
├── robot.launch.py                  # 메인 로봇 하드웨어 런치
├── camera.launch.py                 # 카메라 센서 런치
├── rviz2.launch.py                  # 시각화 런치
└── turtlebot3_state_publisher.launch.py  # 로봇 상태 발행자
```

##### `robot.launch.py` - 메인 하드웨어 런치
**기능:**
- 환경 변수에서 로봇 모델 감지 (`TURTLEBOT3_MODEL`)
- 적절한 파라미터 파일 로드
- 하드웨어 인터페이스와 함께 `turtlebot3_node` 런치
- 올바른 URDF로 로봇 상태 발행자 설정
- 변환 트리 설정

**런치 시퀀스:**
```python
# robot.launch.py:19-30의 주요 구성 요소
from launch_ros.actions import Node
from launch_ros.actions import PushRosNamespace

def generate_launch_description():
    # 환경 변수 감지
    # 파라미터 파일 선택
    # 노드 설정
    # LaunchDescription 반환
```

##### `camera.launch.py` - 카메라 시스템 런치
**기능:**
- USB 카메라 또는 Raspberry Pi 카메라 설정
- 카메라 캘리브레이션 파라미터 설정
- 카메라 드라이버 노드 런치
- 카메라 정보 및 이미지 토픽 발행

#### 설정 파라미터

##### 로봇 모델 파라미터
```yaml
# 각 모델의 파라미터 구조
robot_model_configs:
  burger:
    wheel_separation: 0.160        # 미터
    wheel_radius: 0.033           # 미터
    max_linear_velocity: 0.22     # m/s
    max_angular_velocity: 2.84    # rad/s
    
  waffle:
    wheel_separation: 0.287       # 미터
    wheel_radius: 0.033          # 미터
    max_linear_velocity: 0.26    # m/s
    max_angular_velocity: 1.82   # rad/s
    
  waffle_pi:
    wheel_separation: 0.287      # 미터  
    wheel_radius: 0.033         # 미터
    max_linear_velocity: 0.26   # m/s
    max_angular_velocity: 1.82  # rad/s
```

##### 하드웨어 설정 파일
```
param/
├── burger.yaml              # Burger 전용 파라미터
├── waffle.yaml              # Waffle 전용 파라미터
├── waffle_pi.yaml           # Waffle Pi 전용 파라미터
└── humble/                  # ROS 2 Humble 전용 설정
    ├── burger.yaml
    ├── waffle.yaml
    └── waffle_pi.yaml
```

#### 스크립트 파일
```
script/
├── 99-turtlebot3-cdc.rules  # USB 장치 감지를 위한 udev 규칙
└── create_udev_rules        # udev 규칙 설치 스크립트
```

#### 의존성
- **패키지:** `turtlebot3_node`, `turtlebot3_description`
- **ROS 2:** `robot_state_publisher`, `joint_state_publisher`
- **런치:** `launch_ros`, `launch`

---

### 패키지: `turtlebot3_description`
**위치:** `src/turtlebot3/turtlebot3_description/`  
**타입:** 로봇 모델 정의  
**언어:** URDF/Xacro  

#### 목적
모든 TurtleBot3 변형에 대한 완전한 로봇 모델 기술(URDF)을 포함합니다. 시뮬레이션 및 실제 운영을 위한 기하학적, 관성, 시각적 속성을 제공합니다.

#### URDF 모델 파일

##### 로봇 모델
```
urdf/
├── common_properties.urdf          # 공유 속성 및 매크로
├── turtlebot3_burger.urdf         # Burger 모델 정의
├── turtlebot3_waffle.urdf         # Waffle 모델 정의
└── turtlebot3_waffle_pi.urdf      # Waffle Pi 모델 정의
```

##### 메시 리소스
```
meshes/
├── bases/                         # 로봇 베이스 메시
│   ├── burger_base.stl
│   ├── waffle_base.stl
│   └── waffle_pi_base.stl
├── sensors/                       # 센서 메시  
│   ├── lds_lfcd_lds01.stl        # LiDAR 센서
│   ├── r200.stl                  # Intel RealSense
│   └── raspicam.stl              # Raspberry Pi 카메라
└── wheels/                        # 휠 메시
    ├── left_tire.stl
    ├── right_tire.stl
    └── tire.stl
```

#### 로봇 사양

##### TurtleBot3 Burger
```xml
<!-- 물리적 속성 -->
<robot name="turtlebot3_burger">
    <property name="base_width" value="0.160"/>
    <property name="base_length" value="0.178"/>
    <property name="base_height" value="0.192"/>
    <property name="wheel_radius" value="0.033"/>
    <property name="wheel_width" value="0.021"/>
    
    <!-- 질량 속성 -->
    <property name="base_mass" value="1.0"/>
    <property name="wheel_mass" value="0.1"/>
</robot>
```

##### TurtleBot3 Waffle/Waffle Pi
```xml
<!-- 물리적 속성 -->
<robot name="turtlebot3_waffle">
    <property name="base_width" value="0.281"/>
    <property name="base_length" value="0.306"/> 
    <property name="base_height" value="0.141"/>
    <property name="wheel_radius" value="0.033"/>
    <property name="wheel_width" value="0.021"/>
    
    <!-- 질량 속성 -->
    <property name="base_mass" value="1.8"/>
    <property name="wheel_mass" value="0.1"/>
</robot>
```

#### 센서 통합

##### LiDAR 설정
```xml
<!-- LDS (레이저 거리 센서) -->
<joint name="scan_joint" type="fixed">
    <parent link="base_link"/>
    <child link="base_scan"/>
    <origin xyz="-0.032 0 0.171" rpy="0 0 0"/>
</joint>

<link name="base_scan">
    <visual>
        <geometry>
            <mesh filename="package://turtlebot3_description/meshes/sensors/lds.stl"/>
        </geometry>
    </visual>
</link>
```

##### 카메라 통합 (Waffle Pi)
```xml
<!-- Raspberry Pi 카메라 -->
<joint name="camera_joint" type="fixed">
    <parent link="base_link"/>
    <child link="camera_link"/>
    <origin xyz="0.073 -0.011 0.084" rpy="0 0 0"/>
</joint>
```

#### 시각화 설정
```
rviz/
└── model.rviz                     # RViz 시각화 설정
```

#### 의존성
- **ROS 2:** `robot_state_publisher`, `joint_state_publisher_gui`
- **URDF:** `xacro`, `urdf_parser`
- **시각화:** `rviz2`

---

### 패키지: `turtlebot3_cartographer`
**위치:** `src/turtlebot3/turtlebot3_cartographer/`  
**타입:** SLAM 알고리즘  
**언어:** Python (런치 파일) 및 Lua (설정)  

#### 목적
Google Cartographer를 사용한 동시 위치 추정 및 매핑(SLAM) 기능을 제공합니다. LiDAR 데이터를 사용하여 실시간으로 환경 맵을 생성합니다.

#### 런치 파일
```python
launch/
├── cartographer.launch.py          # Cartographer SLAM 런치
└── occupancy_grid.launch.py        # 점유 그리드 맵 생성
```

#### 설정 파일
```lua
config/
└── turtlebot3_lds_2d.lua           # TurtleBot3 LiDAR용 Cartographer 설정
```

#### Cartographer 설정
```lua
-- turtlebot3_lds_2d.lua의 주요 설정
include "map_builder.lua"
include "trajectory_builder.lua"

options = {
  map_builder = MAP_BUILDER,
  trajectory_builder = TRAJECTORY_BUILDER,
  map_frame = "map",
  tracking_frame = "base_footprint",
  published_frame = "base_footprint",
  odom_frame = "odom",
  provide_odom_frame = true,
  publish_frame_projected_to_2d = false,
  use_odometry = false,
  use_nav_sat = false,
  use_landmarks = false,
  num_laser_scans = 1,
  num_multi_echo_laser_scans = 0,
  num_subdivisions_per_laser_scan = 10,
  num_point_clouds = 0,
  lookup_transform_timeout_sec = 0.2,
  submap_publish_period_sec = 0.3,
  pose_publish_period_sec = 5e-3,
  trajectory_publish_period_sec = 30e-3,
}
```

#### RViz 설정
```
rviz/
└── tb3_cartographer.rviz           # Cartographer 전용 RViz 설정
```

#### 의존성
- **패키지:** `turtlebot3_bringup`, `cartographer_ros`
- **ROS 2:** `tf2`, `sensor_msgs`
- **외부:** Google Cartographer

---

### 패키지: `turtlebot3_navigation2`
**위치:** `src/turtlebot3/turtlebot3_navigation2/`  
**타입:** 자율 네비게이션  
**언어:** Python (런치 파일) 및 YAML (설정)  

#### 목적
ROS 2 Navigation2 스택을 사용하여 자율 네비게이션 기능을 제공합니다. 경로 계획, 장애물 회피, 지역화를 포함합니다.

#### 런치 파일
```python
launch/
└── navigation2.launch.py           # Nav2 스택 런치
```

#### 맵 파일
```
map/
├── map.pgm                         # 점유 그리드 맵 이미지
└── map.yaml                        # 맵 메타데이터
```

#### 네비게이션 파라미터
```yaml
param/
├── burger.yaml                     # Burger용 Nav2 파라미터
├── burger_cam.yaml                 # 카메라 포함 Burger 파라미터
├── waffle.yaml                     # Waffle용 Nav2 파라미터
├── waffle_pi.yaml                  # Waffle Pi용 Nav2 파라미터
└── humble/                         # ROS 2 Humble 전용 설정
    ├── burger.yaml
    ├── burger_cam.yaml
    ├── waffle.yaml
    └── waffle_pi.yaml
```

#### 주요 Nav2 설정
```yaml
# 전역 계획기 설정
planner_server:
  ros__parameters:
    expected_planner_frequency: 20.0
    use_sim_time: True
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_navfn_planner/NavfnPlanner"
      tolerance: 0.5
      use_astar: false
      allow_unknown: true

# 지역 계획기 설정
controller_server:
  ros__parameters:
    use_sim_time: True
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    progress_checker_plugin: "progress_checker"
    goal_checker_plugins: ["general_goal_checker"]
    controller_plugins: ["FollowPath"]
```

#### RViz 설정
```
rviz/
└── tb3_navigation2.rviz            # Navigation2 전용 RViz 설정
```

#### 의존성
- **패키지:** `turtlebot3_bringup`, `nav2_bringup`
- **ROS 2:** Navigation2 스택
- **외부:** `nav2_bringup`, `nav2_lifecycle_manager`

---

### 패키지: `turtlebot3_teleop`
**위치:** `src/turtlebot3/turtlebot3_teleop/`  
**타입:** 원격 조작  
**언어:** Python  

#### 목적
키보드를 사용한 원격 조작 기능을 제공합니다. 수동 로봇 제어 및 테스트를 위한 사용자 인터페이스입니다.

#### 소스 구조
```python
turtlebot3_teleop/
├── __init__.py                     # 패키지 초기화
└── script/
    ├── __init__.py
    └── teleop_keyboard.py          # 키보드 원격 조작 노드
```

#### 키 매핑
```
키보드 제어:
   u    i    o
   j    k    l
   m    ,    .

q/z : 최대 선속도 증가/감소 (10%)
w/x : 현재 선속도 증가/감소 (10%)
e/c : 최대 각속도 증가/감소 (10%)
r/v : 현재 각속도 증가/감소 (10%)

스페이스바: 강제 정지
s : 속도를 0으로 설정

CTRL-C : 종료
```

#### 의존성
- **ROS 2:** `rclpy`, `geometry_msgs`
- **시스템:** 터미널 입력 처리

---

### 패키지: `turtlebot3_example`
**위치:** `src/turtlebot3/turtlebot3_example/`  
**타입:** 예제/튜토리얼  
**언어:** Python  

#### 목적
TurtleBot3 API 사용법을 보여주는 포괄적인 예제 프로그램들을 제공합니다. 다양한 로봇 제어 및 센서 활용 방법을 시연합니다.

#### 예제 프로그램

##### 움직임 제어 예제
```python
turtlebot3_example/
├── turtlebot3_absolute_move/
│   └── turtlebot3_absolute_move.py     # 절대 위치 이동
└── turtlebot3_relative_move/
    └── turtlebot3_relative_move.py     # 상대 위치 이동
```

##### 센서 활용 예제
```python
turtlebot3_example/
└── turtlebot3_obstacle_detection/
    └── turtlebot3_obstacle_detection.py # 장애물 감지 및 회피
```

##### 상호작용 예제
```python
turtlebot3_example/
└── turtlebot3_interactive_marker/
    └── turtlebot3_interactive_marker.py # RViz 대화형 마커
```

##### 미션 예제
```python
turtlebot3_example/
└── turtlebot3_patrol/
    ├── turtlebot3_patrol_client.py     # 순찰 미션 클라이언트
    └── turtlebot3_patrol_server.py     # 순찰 미션 서버
```

#### 의존성
- **패키지:** `turtlebot3_msgs`, `geometry_msgs`, `sensor_msgs`
- **ROS 2:** `rclpy`, `action_msgs`, `tf2_ros`

---

## Autorace 패키지 그룹

Autorace 패키지 그룹은 TurtleBot3의 자율주행 레이싱 기능을 제공합니다. 컴퓨터 비전 기반 라인 추종, 신호등 감지, 교통 표지판 인식, 미션 수행 등의 고급 자율주행 기능을 포함합니다.

### 패키지: `turtlebot3_autorace` (메타패키지)
**위치:** `src/turtlebot3_autorace/turtlebot3_autorace/`  
**타입:** 메타 패키지  
**언어:** 패키지 정의만  

#### 목적
자율주행 레이싱을 위한 모든 필요한 패키지들을 통합하는 메타패키지입니다. 카메라 캘리브레이션, 객체 감지, 미션 제어 패키지들의 의존성을 관리합니다.

#### 패키지 의존성
```xml
<depend>turtlebot3_autorace_camera</depend>
<depend>turtlebot3_autorace_detect</depend>
<depend>turtlebot3_autorace_mission</depend>
```

---

### 패키지: `turtlebot3_autorace_camera`
**위치:** `src/turtlebot3_autorace/turtlebot3_autorace_camera/`  
**타입:** 카메라 처리  
**언어:** Python  

#### 목적
자율주행을 위한 카메라 캘리브레이션 및 이미지 전처리 기능을 제공합니다. 내부/외부 캘리브레이션, 이미지 보정, 투영 변환을 포함합니다.

#### 런치 파일
```python
launch/
├── extrinsic_camera_calibration.launch.py  # 외부 캘리브레이션
└── intrinsic_camera_calibration.launch.py  # 내부 캘리브레이션
```

#### 소스 파일
```python
turtlebot3_autorace_camera/
├── __init__.py
├── image_compensation.py        # 이미지 보정
└── image_projection.py          # 투영 변환
```

#### 캘리브레이션 설정
```yaml
calibration/
└── extrinsic_calibration/
    ├── compensation.yaml        # 보정 파라미터
    └── projection.yaml          # 투영 파라미터
```

##### 내부 캘리브레이션 파라미터
```yaml
# 카메라 내부 파라미터
camera_matrix:
  rows: 3
  cols: 3
  data: [fx, 0, cx,
         0, fy, cy,
         0, 0, 1]

distortion_coefficients:
  rows: 1
  cols: 5
  data: [k1, k2, p1, p2, k3]
```

##### 외부 캘리브레이션 파라미터
```yaml
# 투영 변환 매트릭스
projection_matrix:
  rows: 3
  cols: 3
  data: [a11, a12, a13,
         a21, a22, a23,
         a31, a32, a33]

# 보정 파라미터
brightness: 0
contrast: 1.0
```

#### 의존성
- **ROS 2:** `rclpy`, `cv_bridge`, `sensor_msgs`
- **외부:** `OpenCV`, `NumPy`

---

### 패키지: `turtlebot3_autorace_detect`
**위치:** `src/turtlebot3_autorace/turtlebot3_autorace_detect/`  
**타입:** 컴퓨터 비전 알고리즘  
**언어:** Python  

#### 목적
자율주행을 위한 다양한 객체 감지 및 라인 추종 알고리즘을 제공합니다. 차선 감지, 신호등 인식, 교통 표지판 감지 기능을 포함합니다.

#### 런치 파일
```python
launch/
├── detect_lane.launch.py            # 차선 감지
├── detect_level_crossing.launch.py  # 건널목 감지
├── detect_sign.launch.py            # 표지판 감지
└── detect_traffic_light.launch.py   # 신호등 감지
```

#### 감지 알고리즘 모듈

##### 차선 및 교통 객체 감지
```python
turtlebot3_autorace_detect/
├── __init__.py
├── detect_lane.py                   # 차선 감지 알고리즘
├── detect_traffic_light.py          # 신호등 감지
├── detect_level_crossing.py         # 건널목 감지
└── detect_level_crossing_sign.py    # 건널목 표지판 감지
```

##### 교통 표지판 감지
```python
turtlebot3_autorace_detect/
├── detect_construction_sign.py      # 공사 표지판 감지
├── detect_intersection_sign.py      # 교차로 표지판 감지
├── detect_parking_sign.py           # 주차 표지판 감지
└── detect_tunnel_sign.py            # 터널 표지판 감지
```

#### 감지 파라미터 설정

##### 차선 감지 파라미터
```yaml
# param/lane/lane.yaml
lane_detection:
  hue_white_l: 0
  hue_white_h: 179
  saturation_white_l: 0  
  saturation_white_h: 30
  lightness_white_l: 200
  lightness_white_h: 255
  
  hue_yellow_l: 10
  hue_yellow_h: 127
  saturation_yellow_l: 70
  saturation_yellow_h: 255
  lightness_yellow_l: 95
  lightness_yellow_h: 255
```

##### 신호등 감지 파라미터
```yaml
# param/traffic_light/traffic_light.yaml
traffic_light:
  red_lower: [0, 50, 50]
  red_upper: [10, 255, 255]
  green_lower: [50, 50, 50]
  green_upper: [70, 255, 255]
  yellow_lower: [20, 50, 50]
  yellow_upper: [30, 255, 255]
```

##### 건널목 감지 파라미터
```yaml
# param/level/level.yaml
level_crossing:
  hue_red_l: 0
  hue_red_h: 10
  saturation_red_l: 70
  saturation_red_h: 255
  lightness_red_l: 95
  lightness_red_h: 255
```

#### 표지판 이미지 리소스
```
image/
├── construction.png    # 공사 표지판 템플릿
├── intersection.png    # 교차로 표지판 템플릿
├── left.png           # 좌회전 표지판 템플릿
├── parking.png        # 주차 표지판 템플릿
├── right.png          # 우회전 표지판 템플릿
├── stop.png           # 정지 표지판 템플릿
└── tunnel.png         # 터널 표지판 템플릿
```

#### 발행 토픽
```yaml
/detect/lane:              # std_msgs/UInt8 - 차선 상태
/detect/traffic_light:     # std_msgs/UInt8 - 신호등 상태
/detect/sign:              # std_msgs/UInt8 - 표지판 ID
/detect/level_crossing:    # std_msgs/UInt8 - 건널목 상태
```

#### 의존성
- **패키지:** `turtlebot3_autorace_camera`
- **ROS 2:** `rclpy`, `cv_bridge`, `sensor_msgs`, `std_msgs`
- **외부:** `OpenCV`, `NumPy`

---

### 패키지: `turtlebot3_autorace_mission`
**위치:** `src/turtlebot3_autorace/turtlebot3_autorace_mission/`  
**타입:** 미션 제어  
**언어:** Python  

#### 목적
자율주행 레이싱 미션의 고수준 제어 로직을 제공합니다. 차선 추종, 장애물 회피, 미션 시나리오 실행을 포함합니다.

#### 런치 파일
```python
launch/
├── control_lane.launch.py           # 차선 추종 제어
├── mission_construction.launch.py   # 공사 구간 미션
└── mission_tunnel.launch.py         # 터널 통과 미션
```

#### 미션 제어 모듈
```python
turtlebot3_autorace_mission/
├── __init__.py
├── control_lane.py          # 차선 추종 제어기
├── avoid_construction.py    # 공사 구간 회피
└── mission_tunnel.py        # 터널 통과 제어
```

#### 차선 추종 제어 알고리즘
```python
# control_lane.py의 주요 기능
class ControlLane:
    def __init__(self):
        self.sub_lane = self.create_subscription(
            UInt8, '/detect/lane', self.cbFollowLane, 10)
        self.pub_cmd_vel = self.create_publisher(
            Twist, '/cmd_vel', 10)
    
    def cbFollowLane(self, desired_center):
        # PID 제어기를 사용한 차선 추종
        error = desired_center - self.center_x
        
        # PID 계산
        self.pid_error = error
        self.pid_output = (
            self.Kp * error + 
            self.Ki * self.pid_error_sum + 
            self.Kd * (error - self.pid_error_prev)
        )
```

#### 네비게이션 설정
```yaml
# param/navigation.yaml
navigation:
  controller:
    frequency: 20.0
    max_vel_x: 0.22
    max_vel_theta: 2.84
    min_vel_x: -0.22
    min_vel_theta: -2.84
    
  local_planner:
    max_vel_x: 0.22
    min_vel_x: 0.08
    max_vel_theta: 1.82
    min_vel_theta: -1.82
```

#### 맵 파일
```
map/
├── map.pgm              # 레이싱 트랙 맵 이미지
└── map.yaml             # 맵 메타데이터
```

#### 구독 토픽
```yaml
/detect/lane:              # std_msgs/UInt8 - 차선 감지 결과
/detect/traffic_light:     # std_msgs/UInt8 - 신호등 상태
/detect/sign:              # std_msgs/UInt8 - 표지판 감지
/scan:                     # sensor_msgs/LaserScan - LiDAR 데이터
```

#### 발행 토픽
```yaml
/cmd_vel:                  # geometry_msgs/Twist - 속도 명령
/goal_pose:                # geometry_msgs/PoseStamped - 목표 위치
```

#### 의존성
- **패키지:** `turtlebot3_autorace_detect`, `nav2_bringup`
- **ROS 2:** `rclpy`, `geometry_msgs`, `std_msgs`
- **외부:** Navigation2 스택

---

## 시뮬레이션 패키지 그룹

시뮬레이션 패키지 그룹은 가상 환경에서 TurtleBot3를 테스트하고 개발할 수 있는 도구들을 제공합니다. Gazebo 시뮬레이션, 가상 하드웨어, 매니퓰레이터 시뮬레이션을 포함합니다.

### 패키지: `turtlebot3_simulations` (메타패키지)
**위치:** `src/turtlebot3_simulations/turtlebot3_simulations/`  
**타입:** 메타 패키지  
**언어:** 패키지 정의만  

#### 목적
모든 시뮬레이션 관련 패키지들을 통합하는 메타패키지입니다. 가상 환경 테스트를 위한 완전한 시뮬레이션 생태계를 제공합니다.

#### 패키지 의존성
```xml
<depend>turtlebot3_fake_node</depend>
<depend>turtlebot3_gazebo</depend>
<depend>turtlebot3_manipulation_gazebo</depend>
```

---

### 패키지: `turtlebot3_fake_node`
**위치:** `src/turtlebot3_simulations/turtlebot3_fake_node/`  
**타입:** 가상 하드웨어  
**언어:** C++  

#### 목적
실제 하드웨어 없이 TurtleBot3의 기본 기능을 시뮬레이션하는 가상 노드를 제공합니다. 간단한 테스트 및 알고리즘 개발에 사용됩니다.

#### 소스 파일
```cpp
src/
└── turtlebot3_fake_node.cpp     # 가상 하드웨어 시뮬레이션
```

#### 런치 파일
```python
launch/
├── turtlebot3_fake_node.launch.py  # 가상 노드 런치
└── rviz2.launch.py                 # RViz 시각화
```

#### 파라미터 파일
```yaml
param/
├── burger.yaml                     # Burger 가상 파라미터
├── waffle.yaml                     # Waffle 가상 파라미터
└── waffle_pi.yaml                  # Waffle Pi 가상 파라미터
```

#### 가상 하드웨어 기능
- **오도메트리 시뮬레이션:** 휠 엔코더 데이터 생성
- **조인트 상태 발행:** 가상 모터 위치 정보
- **속도 명령 처리:** `/cmd_vel` 토픽 구독 및 처리
- **변환 트리 발행:** TF 데이터 생성

#### 의존성
- **패키지:** `turtlebot3_description`
- **ROS 2:** `rclcpp`, `tf2`, `nav_msgs`

---

### 패키지: `turtlebot3_gazebo`
**위치:** `src/turtlebot3_simulations/turtlebot3_gazebo/`  
**타입:** Gazebo 시뮬레이션  
**언어:** C++ 및 Python  

#### 목적
Gazebo 물리 시뮬레이터를 사용한 완전한 TurtleBot3 시뮬레이션을 제공합니다. 다양한 환경과 센서 시뮬레이션을 포함합니다.

#### 런치 파일
```python
launch/
├── empty_world.launch.py                # 빈 환경
├── multi_robot.launch.py                # 멀티 로봇
├── multi_spawn_turtlebot3.launch.py     # 다중 로봇 생성
├── robot_state_publisher.launch.py     # 로봇 상태 발행자
├── spawn_turtlebot3.launch.py           # 단일 로봇 생성
├── turtlebot3_autorace_2020.launch.py   # 자율주행 트랙
├── turtlebot3_dqn_stage1.launch.py      # 강화학습 스테이지 1
├── turtlebot3_dqn_stage2.launch.py      # 강화학습 스테이지 2
├── turtlebot3_dqn_stage3.launch.py      # 강화학습 스테이지 3
├── turtlebot3_dqn_stage4.launch.py      # 강화학습 스테이지 4
├── turtlebot3_house.launch.py           # 집 환경
└── turtlebot3_world.launch.py           # 기본 월드
```

#### Gazebo 월드 파일
```xml
worlds/
├── empty_world.world                    # 빈 환경
├── turtlebot3_autorace_2020.world       # 자율주행 트랙
├── turtlebot3_autorace_2020_fixed.world # 수정된 자율주행 트랙
├── turtlebot3_dqn_stage1.world          # DQN 훈련 환경 1
├── turtlebot3_dqn_stage2.world          # DQN 훈련 환경 2
├── turtlebot3_dqn_stage3.world          # DQN 훈련 환경 3
├── turtlebot3_dqn_stage4.world          # DQN 훈련 환경 4
├── turtlebot3_house.world               # 실내 환경
└── turtlebot3_world.world               # 기본 테스트 환경
```

#### Gazebo 플러그인
```cpp
src/
├── obstacle1.cpp                        # 동적 장애물 1
├── obstacle2.cpp                        # 동적 장애물 2
├── obstacles.cpp                        # 장애물 관리
├── traffic_bar_plugin.cpp               # 교통 바 플러그인
├── traffic_light_plugin.cpp             # 신호등 플러그인
└── turtlebot3_drive.cpp                 # 로봇 드라이브 제어
```

#### URDF 모델 (Gazebo 전용)
```xml
urdf/
├── common_properties.urdf               # 공통 속성
├── turtlebot3_burger.urdf              # Burger Gazebo 모델
├── turtlebot3_burger_cam.urdf          # 카메라 포함 Burger
├── turtlebot3_waffle.urdf              # Waffle Gazebo 모델
└── turtlebot3_waffle_pi.urdf           # Waffle Pi Gazebo 모델
```

#### 3D 모델 리소스
```
models/
├── turtlebot3_autorace_2020/           # 자율주행 트랙 모델
├── turtlebot3_dqn_world/               # DQN 환경 모델
├── turtlebot3_house/                   # 집 환경 모델
└── turtlebot3_world/                   # 기본 환경 모델
```

#### RViz 설정
```
rviz/
└── tb3_gazebo.rviz                     # Gazebo 시뮬레이션용 RViz
```

#### 의존성
- **패키지:** `turtlebot3_description`, `turtlebot3_bringup`
- **ROS 2:** `gazebo_ros`, `robot_state_publisher`
- **외부:** Gazebo, `gazebo_plugins`

---

### 패키지: `turtlebot3_manipulation_gazebo`
**위치:** `src/turtlebot3_simulations/turtlebot3_manipulation_gazebo/`  
**타입:** 매니퓰레이터 시뮬레이션  
**언어:** Xacro 및 Python  

#### 목적
TurtleBot3에 로봇 팔(OpenManipulator-X)을 장착한 시뮬레이션을 제공합니다. 매니퓰레이션 작업 및 복합 로봇 시스템 테스트에 사용됩니다.

#### 런치 파일
```python
launch/
├── base.launch.py                       # 기본 매니퓰레이션 설정
├── fake.launch.py                       # 가상 매니퓰레이터
├── gazebo.launch.py                     # Gazebo 매니퓰레이션
└── turtlebot3_home_service_challenge.launch.py  # 홈 서비스 챌린지
```

#### URDF/Xacro 모델
```xml
urdf/
├── open_manipulator_x.urdf.xacro       # OpenManipulator-X 모델
├── turtlebot3_manipulation.urdf.xacro  # 통합 로봇 모델
└── turtlebot3_waffle_pi.urdf.xacro     # Waffle Pi 베이스
```

#### Gazebo 전용 설정
```xml
gazebo/
├── materials.xacro                      # 재료 속성
├── open_manipulator_x.gazebo.xacro     # 매니퓰레이터 Gazebo 설정
└── turtlebot3_waffle_pi.gazebo.xacro   # 베이스 로봇 Gazebo 설정
```

#### ROS 2 Control 설정
```xml
ros2_control/
└── turtlebot3_manipulation_system.ros2_control.xacro  # 제어 시스템 설정
```

#### 컨트롤러 설정
```yaml
config/
├── gazebo_controller_manager.yaml      # Gazebo 컨트롤러 관리자
└── hardware_controller_manager.yaml    # 하드웨어 컨트롤러 관리자
```

#### 월드 파일
```xml
worlds/
└── turtlebot3_home_service_challenge.world  # 홈 서비스 챌린지 환경
```

#### 메시 리소스
```
meshes/
├── open_manipulator_x/                  # 매니퓰레이터 메시
└── turtlebot3_waffle_pi/               # 베이스 로봇 메시
```

#### RViz 설정
```
rviz/
└── turtlebot3_manipulation.rviz        # 매니퓰레이션 전용 RViz
```

#### 의존성
- **패키지:** `turtlebot3_gazebo`, `open_manipulator_x_description`
- **ROS 2:** `ros2_control`, `ros2_controllers`
- **외부:** `moveit2`, `gazebo_ros2_control`

---

## 메시지 및 인터페이스 패키지

### 패키지: `turtlebot3_msgs`
**위치:** `src/turtlebot3_msgs/`  
**타입:** 인터페이스 정의  
**언어:** 인터페이스 정의 언어 (IDL)  

#### 목적
TurtleBot3 생태계 전체에서 사용되는 사용자 정의 메시지, 서비스, 액션 인터페이스를 정의합니다.

#### 메시지 정의
```idl
msg/
├── SensorState.msg          # 센서 상태 집계
├── Sound.msg                # 사운드 제어
└── VersionInfo.msg          # 버전 정보
```

##### SensorState.msg
```idl
# 통합 센서 상태 메시지
Header header
uint8 bumper
float32 cliff
float32 sonar
float32 illumination
float32 led
float32 button
float32 battery
```

##### Sound.msg
```idl
# 사운드 재생 제어
uint8 value
# 사운드 타입 정의
uint8 OFF = 0
uint8 ON = 1
uint8 LOW_BATTERY = 2
uint8 ERROR = 3
uint8 BUTTON1 = 4
uint8 BUTTON2 = 5
```

#### 서비스 정의
```idl
srv/
├── Dqn.srv                  # 강화학습 DQN 서비스
├── Goal.srv                 # 목표 설정 서비스
└── Sound.srv                # 사운드 서비스
```

#### 액션 정의
```idl
action/
└── Patrol.action           # 순찰 액션
```

#### 의존성
- **ROS 2:** `rosidl_default_generators`, `std_msgs`, `geometry_msgs`

---

## 의존성 분석

### 패키지 의존성 그래프

```mermaid
graph TB
    subgraph "하드웨어 계층"
        A[dynamixel_sdk]
        B[dynamixel_sdk_custom_interfaces]
        C[dynamixel_sdk_examples]
    end
    
    subgraph "인터페이스 계층"
        D[turtlebot3_msgs]
    end
    
    subgraph "하드웨어 추상화 계층"
        E[turtlebot3_node]
        F[turtlebot3_description]
    end
    
    subgraph "기능 계층"
        G[turtlebot3_bringup]
        H[turtlebot3_cartographer]
        I[turtlebot3_navigation2]
        J[turtlebot3_teleop]
        K[turtlebot3_example]
    end
    
    subgraph "응용 계층"
        L[turtlebot3_autorace_camera]
        M[turtlebot3_autorace_detect]
        N[turtlebot3_autorace_mission]
    end
    
    subgraph "시뮬레이션 계층"
        O[turtlebot3_fake_node]
        P[turtlebot3_gazebo]
        Q[turtlebot3_manipulation_gazebo]
    end
    
    subgraph "메타 계층"
        R[turtlebot3]
        S[turtlebot3_autorace]
        T[turtlebot3_simulations]
    end
    
    A --> E
    B --> C
    D --> E
    E --> G
    F --> G
    G --> H
    G --> I
    G --> J
    G --> K
    G --> L
    L --> M
    M --> N
    F --> O
    F --> P
    P --> Q
    E --> R
    G --> R
    H --> R
    I --> R
    J --> R
    K --> R
    L --> S
    M --> S
    N --> S
    O --> T
    P --> T
    Q --> T
```

### 빌드 순서 및 의존성

#### 1단계: 기본 인터페이스 및 유틸리티
1. `turtlebot3_msgs`
2. `dynamixel_sdk_custom_interfaces`
3. `dynamixel_sdk`

#### 2단계: 하드웨어 추상화
4. `dynamixel_sdk_examples`
5. `turtlebot3_description`
6. `turtlebot3_node`

#### 3단계: 기본 기능
7. `turtlebot3_bringup`
8. `turtlebot3_teleop`
9. `turtlebot3_fake_node`

#### 4단계: 고급 기능
10. `turtlebot3_cartographer`
11. `turtlebot3_navigation2`
12. `turtlebot3_example`
13. `turtlebot3_gazebo`

#### 5단계: 응용 기능
14. `turtlebot3_autorace_camera`
15. `turtlebot3_autorace_detect`
16. `turtlebot3_autorace_mission`
17. `turtlebot3_manipulation_gazebo`

#### 6단계: 메타 패키지
18. `turtlebot3`
19. `turtlebot3_autorace`
20. `turtlebot3_simulations`
21. `linetracking` (루트 패키지)

### 패키지 상호작용 매트릭스

| 패키지 | 의존 패키지 수 | 피의존 패키지 수 | 복잡도 등급 |
|--------|---------------|----------------|------------|
| `dynamixel_sdk` | 0 | 5 | 기본 |
| `turtlebot3_msgs` | 0 | 8 | 기본 |
| `turtlebot3_node` | 3 | 6 | 중간 |
| `turtlebot3_bringup` | 4 | 7 | 높음 |
| `turtlebot3_description` | 0 | 9 | 기본 |
| `turtlebot3_autorace_detect` | 5 | 2 | 높음 |
| `turtlebot3_gazebo` | 6 | 1 | 최고 |

---

## 결론

이 문서는 TurtleBot3 LineTracking 워크스페이스의 완전한 패키지 구조와 의존성을 상세히 분석했습니다. 총 22개의 패키지가 5개의 주요 그룹으로 체계적으로 구성되어 있으며, 각 패키지는 특정 기능과 역할을 담당합니다.

### 주요 특징
- **모듈식 설계:** 각 패키지가 독립적 기능을 제공하면서도 통합된 시스템 구성
- **계층적 구조:** 하드웨어에서 응용까지 명확한 계층 분리
- **확장성:** 새로운 기능 추가 및 기존 기능 수정이 용이한 구조
- **재사용성:** 패키지 간 의존성 최소화로 개별 사용 가능

### 활용 방안
1. **개발 참조:** 새로운 패키지 개발 시 구조 및 의존성 참조
2. **디버깅 가이드:** 문제 발생 시 패키지 간 연관성 파악
3. **시스템 이해:** 전체 시스템의 동작 원리 이해
4. **확장 계획:** 새로운 기능 추가 시 최적 위치 결정

이 문서를 통해 TurtleBot3 LineTracking 시스템의 전체적인 구조를 파악하고, 효율적인 개발 및 유지보수를 수행할 수 있습니다.

---

*본 문서는 TurtleBot3 LineTracking 워크스페이스 v1.0.0 기준으로 작성되었으며, 지속적인 업데이트가 필요합니다.*