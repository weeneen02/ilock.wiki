Welcome to the ilock wiki!

#블루노 비틀의 3가지 MAC 주소
1. 0xC4BE84DE3D5E   == Central
2. 0xC4BE84DE3D1C   == Peripheral
3. 0xC4BE84E3A7E1   == Peripheral
  
#Beetle 끼리 pairing 하는 방법.  Beetle uses BLE.
* AT Command를 쓴다. 자세한 것은 코드 참조.
  
--------------Central----------------Peripheral----------------------  
1. AT+BIND=xxxxxxxxxxxxxxxx|  
2. AT+RESTART -------------|  
3. When restarting....-----| input values : It will be shown.  
  
가장 중요한 것은 Restart!  

#Pull Request 하는법.
먼저 다른 아이디로 접속을 한다.   
1. git clone https://... 입력을 한 뒤 파일을 받아온다.  
2. local 상에서 Branch를 나눠서 코드를 수정하는 것이 좋다.  
3. 해당 Branch에서 수정이 완료한다.  
4. git add -A   
5. git config --global user.email "you@example.com" // 먼저 해주는 것이 좋을듯.  
6. git config --global user.name "your name" // 이것도 먼저해주는 것이 좋을 듯.  
7. git push --set-upstream origin "pull req보내는 곳에 추가하고싶은 branch" // pull req를 위한 브랜치 추가.  
8. git config --global push.default matching //지금 위에 브랜치에 계속 매칭해서 보내고 싶을 때.  
9. git commit -m "~~~" //파일 수정한것에 메세지를 남기자.  
10. git push // 자기 아이디와 비밀번호 치면 된다.   
그 후에는 해당 주인이 보낸사람의 pull req를 받게 되므로 github.com에서 무엇을 고쳤는지 상세히 적어두도록하자.  



