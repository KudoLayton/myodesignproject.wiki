# RXTX

[[공식 홈페이지|-ref http://rxtx.qbang.org/wiki/index.php/Main_Page]]

## 사용 버전
2015년 9월 15일 기준 라즈베리파이 최신 버전인 **RXTX-2.2pre2** 를 사용한다.

[[바이너리 파일 다운로드 링크|-ref http://rxtx.qbang.org/pub/rxtx/rxtx-2.2pre2-bins.zip]]

## 라이브러리 사용법
### 라즈베리 파이 설정
* GPIO 시리얼 통신 포트 사용

[[시리얼 통신 항목 참고|Serial_Communication]]

* RXTX 라이브러리 설치 명령어

`# apt-get install librxtx-java`


### 코드 내 설정
포트를 열고 닫고 커뮤니케이션 하는 것은 일반 RXTX와 동일하나 RXTX 표준 라이브러리에서는 라즈베리 파이의 GPIO 시리얼 포트 이름인 **/dev/ttyAMA0**를 인식하지 못하므로 다음과 같은 명령어를 통해 반드시 포트 등록을 해야한다.

    String SerialPortID = "/dev/ttyAMA0";
    System.setProperty("gnu.io.rxtx.SerialPorts", SerialPortID);

### 단일 **'.java'** 컴파일 및 실행 시
단일 '.java'컴파일 및 실행시에는 다음 명령어를 사용한다.
    javac -cp /usr/share/java/RXTXcomm.jar:. 파일이름.java
    java -Djava.library.path=/usr/lib/jni -cp /usr/share/java/RXTXcomm.jar:. 파일이름

### **'.jar'**로 만들어 실행시
Windows Eclipse상에서 jar파일을 만들 때는 반드시 'Runnable jar'로 export 해야하고 또한 Build setting의 export에서 기존에 사용하던 Windows용 RXTX jar파일은 해제해야한다.(안 그럼 리눅스 용과 충돌을 일으킬 수 있음) 라즈베리 파이로 옮긴 뒤에는 다음과 같은 명령어를 이용하여 RXTX라이브러리를 포함하여 실행한다.
`java -Djava.library.path=/usr/lib/jni -cp /usr/share/java/RXTXcomm.jar:. -jar 파일이름.jar

## 예제
RXTX에 있는 기본적인 TwoWaySerialComm예제를 Raspberry PI의 GPIO Serial에서 사용할 수 있도록 변형한 것이다.

[[원본|-ref http://rxtx.qbang.org/wiki/index.php/Two_way_communcation_with_the_serial_port]]

    import gnu.io.CommPort;
    import gnu.io.CommPortIdentifier;
    import gnu.io.SerialPort;

    import java.io.FileDescriptor;
    import java.io.IOException;
    import java.io.InputStream;
    import java.io.OutputStream;

    public class TwoWaySerialComm
    {
        public TwoWaySerialComm()
        {
            super();
        }
        
        void connect ( String portName ) throws Exception
        {
            CommPortIdentifier portIdentifier = CommPortIdentifier.getPortIdentifier(portName);
            if ( portIdentifier.isCurrentlyOwned() )
            {
                System.out.println("Error: Port is currently in use");
            }
            else
            {
                CommPort commPort = portIdentifier.open(this.getClass().getName(),2000);
                
                if ( commPort instanceof SerialPort )
                {
                    SerialPort serialPort = (SerialPort) commPort;
                    serialPort.setSerialPortParams(9600,SerialPort.DATABITS_8,SerialPort.STOPBITS_1,SerialPort.PARITY_NONE);
                    
                    InputStream in = serialPort.getInputStream();
                    OutputStream out = serialPort.getOutputStream();
                    
                    (new Thread(new SerialReader(in))).start();
                    (new Thread(new SerialWriter(out))).start();

                }
                else
                {
                    System.out.println("Error: Only serial ports are handled by this example.");
                }
            }     
        }
        
        /** */
        public static class SerialReader implements Runnable 
        {
            InputStream in;
            
            public SerialReader ( InputStream in )
            {
                this.in = in;
            }
            
            public void run ()
            {
                byte[] buffer = new byte[1024];
                int len = -1;
                try
                {
                    while ( ( len = this.in.read(buffer)) > -1 )
                    {
                        System.out.print(new String(buffer,0,len));
                    }
                }
                catch ( IOException e )
                {
                    e.printStackTrace();
                }            
            }
        }

        /** */
        public static class SerialWriter implements Runnable 
        {
            OutputStream out;
            
            public SerialWriter ( OutputStream out )
            {
                this.out = out;
            }
            
            public void run ()
            {
                try
                {                
                    int c = 0;
                    while ( ( c = System.in.read()) > -1 )
                    {
                        this.out.write(c);
                    }                
                }
                catch ( IOException e )
                {
                    e.printStackTrace();
                }            
            }
        }
        
        public static void main ( String[] args )
        {
            String SerialPortID = "/dev/ttyAMA0";
            System.setProperty("gnu.io.rxtx.SerialPorts", SerialPortID);
            try
            {
                (new TwoWaySerialComm()).connect(SerialPortID);
            }
            catch ( Exception e )
            {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
    }