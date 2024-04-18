# SuperSocket
1. github [https://github.com/kerryjiang/SuperSocket](https://github.com/kerryjiang/SuperSocket)
2. homepage https://www.supersocket.net/
3. Document v1.6 [https://docs.supersocket.net/v1-6/en-US](https://docs.supersocket.net/v1-6/en-US)
4. C# 네트워크 라이브러리<br/>
최신 버전은 2.0인데 beta버전입니다. 현재는 1.6이 안정화 최신 버전임 (2024.4월 기준)<br/>
1.6버전의 경우 닷넷 프레임워크를 지원하고 닷넷 코어는 지원하지 않습니다. <br/>
(한국 개발자가 SuperSocket이 닷넷코어에서 작동하도록 수정한 버전을 github통해서 공유 중)<br/>
https://github.com/jacking75/SuperSocketLite
5. 프로그램 개발에 1.6을 사용 할 예정<br/>
.net core 기반 개발이 필수일 경우 2.0(beta)를 사용하거나 SuperSocketLite를 사용해야 한다.<br/>
다만, 2.0은 베타이고 SuperSocketLite은 1인 개발자가 유지 중이라 문제 발생 소지가 있음




# DotNetty
1. github [https://github.com/Azure/DotNetty](https://github.com/Azure/DotNetty)
2. Java의 Netty 프로젝트를 .net 환경으로 포팅한 프로젝트



# TODO
* SuperSocket, DotNetty 프로젝트 구조 및 예제 확인
* SuperSocketLite 문서 및 영상 학습
  * 아래 2개 영상은 SuperSocketLite 개발자의 영상 입니다. 
  * [SuperSocketLite Tutorial - Echo Server 만들기](https://www.youtube.com/watch?v=ZgzMuHE43hU)
  * [SuperSocketLite Tutorial - Chat Server 만들기](https://www.youtube.com/watch?v=eiwvQ8NV2h8)
  * [SuperSocketLite 문서 폴더](https://github.com/jacking75/SuperSocketLite/tree/master/Docs)
* SuperSocketLite의 ChatClient, ChatServer를 git에서 받아서 로컬에서 실행 및 테스트 
  * https://github.com/jacking75/SuperSocketLite/tree/master/Tutorials/ChatClient
  * https://github.com/jacking75/SuperSocketLite/tree/master/Tutorials/ChatServer
* SuperSocket 1.6 버전에서 위 ChatClient, ChatServer 생성 테스트
  * .net framework로 해야 하며 UI가 필요하면 winform으로
* 최종적으로 아래와 같은 구조로 테스트 프로그램 생성

![image](https://github.com/k3t7le/LEARNING/assets/61860152/d15068e7-0d77-4f72-acf7-146748f691f1)
