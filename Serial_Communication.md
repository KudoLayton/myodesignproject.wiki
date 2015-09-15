# Serial Communication(시리얼 통신)

## Raspberry PI 설정
본 프로젝트에서는 Raspberry PI의 GPIO Serial 핀을 사용하기 위해 다음과 같은 설정을 하였다.
* /etc/inittab 파일 수정

최하단부에 위치한 내용을 다음과 같이 주석 처리 하였다

`#To:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100`
* /boot/cmdline.txt 파일 수정

내용 중 일부 내용을 삭제하였다

`dwc_otg.lpm_enable=0 console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait`

이 중 **console=ttyAMA0,115200 kgdboc=ttyAMA0,115200**를 삭제하여 다음과 같이 만들었다.

`dwc_otg.lpm_enable=0 rpitestmode=1 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait`

##사용 포트
이전에도 언급 했듯이 Raspberry PI의 GPIO핀에 있는 시리얼 포트(**/dev/ttyAMA0**)를 이용하였다.

##구현
Java에서 제공하는 표준 API중 Serial Comm API가 없기 때문에 [[RXTX]]를 이용하여 구현한다.