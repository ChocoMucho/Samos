# Samos

이만우의 『임베디드 OS 개발 프로젝트』를 따라 ARM 부팅 코드와 임베디드 OS를 구현하는 학습용 저장소입니다. ARMv7-A를 대상으로 하며, QEMU의 `realview-pb-a8` 보드에서 Cortex-A8의 ARM 명령어 모드로 실행합니다.

## 현재 구현

- **부팅** — 주소 `0x00000000`의 예외 벡터에서 시작합니다. 리셋 핸들러가 CPU 모드별 스택을 설정한 뒤 `main()`을 호출합니다.
- **UART 콘솔** — PL011을 통해 부팅 메시지와 `debug_printf()` 출력을 전송합니다. 문자가 들어오면 UART 수신 IRQ 핸들러가 같은 문자를 다시 보냅니다.
- **인터럽트와 타이머** — GIC를 통해 IRQ를 해당 핸들러로 전달합니다. SP804 타이머의 1ms 주기 인터럽트로 소프트웨어 카운터를 증가시킵니다.
- **커널** — 각 태스크의 컨텍스트를 저장하고 복원합니다. 데모 태스크 3개가 `Kernel_yield()`를 호출해 라운드 로빈 순서로 실행됩니다. 커널에는 이벤트 플래그를 설정하고 조회하는 코드도 있습니다.

## 파일 구성

| 경로 | 역할 |
| --- | --- |
| `boot/` | 예외 벡터, 리셋 및 IRQ 핸들러, 부팅과 데모 태스크 |
| `hal/` | 하드웨어 공용 인터페이스와 `rvpb/` 보드의 UART, 타이머, 인터럽트 구현 |
| `kernel/` | 태스크 관리, 컨텍스트 전환, 이벤트 플래그 |
| `lib/` | 콘솔 출력, 지연 함수, ARM CPU 제어 함수 |
| `include/` | CPU 모드 상수, 메모리 맵, 비트 연산 매크로 |
| `samos.ld` | 시작 심벌과 실행 파일의 섹션 배치 |
| `Makefile` | 빌드 및 QEMU·GDB 실행 명령 |

## 빌드와 실행

WSL Ubuntu에서 프로젝트에 필요한 도구를 설치합니다.

```sh
sudo apt update
sudo apt install make gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi qemu-system-arm gdb-multiarch
```

저장소 폴더에서 `make all`로 빌드합니다.

| 결과물 | 용도 |
| --- | --- |
| `build/samos.axf` | QEMU 실행과 GDB 디버깅에 사용하는 ELF 파일 |
| `build/samos.bin` | ELF에서 변환한 원시 바이너리 |
| `build/samos.map` | 섹션과 심벌의 주소를 확인하는 링크 맵 |

```sh
make run
```

터미널에 `Hello World!`가 출력된 뒤, `User Task #0`, `User Task #1`, `User Task #2`가 순서대로 반복 출력됩니다. 문자를 입력하면 UART가 그 문자를 다시 출력합니다. QEMU를 종료하려면 `Ctrl+A`를 눌렀다 떼고 `x`를 누릅니다.

디스어셈블은 `arm-none-eabi-objdump -d build/samos.axf`로 확인합니다. `make clean`은 `build/`를 삭제합니다. 빌드 결과물은 `.gitignore`에 따라 Git에서 제외됩니다.

## GDB로 디버깅

첫 번째 터미널에서 `make debug`를 실행합니다. QEMU는 CPU가 정지한 상태로 TCP 1234번 포트에서 대기합니다. 두 번째 터미널에서 같은 저장소 폴더로 이동해 `make gdb`를 실행하면 `build/samos.axf`의 심벌을 읽고 QEMU에 자동으로 연결합니다.

GDB에서 아래 명령을 순서대로 실행하면 예외 벡터의 명령어를 확인하고, 리셋 핸들러로 한 단계 이동한 다음 `main()`까지 실행할 수 있습니다.

```gdb
x/8i 0x0
si
break main
continue
info registers sp lr pc cpsr
```
