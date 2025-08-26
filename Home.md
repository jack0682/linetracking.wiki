
Home

이 Wiki는 프로젝트의 전체 구조와 실행 방법을 정리한 기술 문서 허브입니다.
여기서는 실행 환경, 설정 파일, 시뮬레이션, 패키지 구조, 하드웨어 인터페이스 등을 종합적으로 다룹니다.

📖 문서 목차
	•	🚀 [Launch File 연결 구조 문서화](https://github.com/jack0682/linetracking/wiki/Home/Launch-File-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0-%EB%AC%B8%EC%84%9C%ED%99%94)
프로젝트 실행을 위한 런치 파일 연결 관계 및 실행 흐름 설명
	•	⚙️ [설정 파일 및 파라미터 문서화](https://github.com/jack0682/linetracking/wiki/Home/%EC%84%A4%EC%A0%95-%ED%8C%8C%EC%9D%BC-%EB%B0%8F-%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0-%EB%AC%B8%EC%84%9C%ED%99%94)
주요 YAML/파라미터 정의와 시스템 동작 방식
	•	🖥️ [시뮬레이션 환경 문서](https://github.com/jack0682/linetracking/wiki/Home/%EC%8B%9C%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%ED%99%98%EA%B2%BD-%EB%AC%B8%EC%84%9C)
Gazebo/ROS2 기반 시뮬레이션 실행 방법 및 테스트 환경
	•	📦 [패키지 구조 및 의존성 문서화](https://github.com/jack0682/linetracking/wiki/Home/%ED%8C%A8%ED%82%A4%EC%A7%80-%EA%B5%AC%EC%A1%B0-%EB%B0%8F-%EC%9D%98%EC%A1%B4%EC%84%B1-%EB%AC%B8%EC%84%9C%ED%99%94)
워크스페이스 구조, 패키지별 역할, 의존성 관리
	•	🔌 [하드웨어 인터페이스 및 드라이버 문서](https://github.com/jack0682/linetracking/wiki/Home/%ED%95%98%EB%93%9C%EC%9B%A8%EC%96%B4-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%EB%B0%8F-%EB%93%9C%EB%9D%BC%EC%9D%B4%EB%B2%84-%EB%AC%B8%EC%84%9C)
실제 로봇/센서/드라이버와의 연결 및 설정

⸻

📌 프로젝트 목적
	•	로봇 시스템의 전 과정 실행을 단계적으로 정리
	•	신규 참여자가 빠르게 이해하고 실험 환경을 복제할 수 있도록 안내
	•	시뮬레이션–실환경 전환 과정에서 발생하는 차이를 최소화