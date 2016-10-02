Welcome to the ilock wiki!  

# TID task IDs and explanations.  
> feature-001 : Beetle coding. (beetle to beetle)  
> feature-002 : Beetle coding. (beetle to raspberry)  
> feature-003 : Beetle coding. (beetle to Android)  


# 중요사실!  
1. 블루노비틀은 peripheral이 데이터 주는것만 가능하다.. --논의중..  
2. Branch naming 하는 법도 중요하다 다음 링크를 참조. https://gist.github.com/digitaljhelms/4287848  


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
  
  
# Local에서 작업할때 리모트 연결하는 방법.  
이 방법은 왜 필요한가!? 그 이유는 간단하다.  
Remote 하면 현재 git에 연결되어있는 Active Branch에 연결이 가능해 즉, push할때 바로 그 쪽으로 연결이 된다는 것.  
하지만 이렇게 안하고 그냥 작업하면 local 내에서만 branch가 생성되고 결국엔 원래있던 master로 머지되고 push하겠지..  
하지만 우리는 branch를 특징별로 여러개 할 꺼니까. 다음을 알아둬야해.  

  1. git branch -r  
이 명령어는 현재 이 repo에 리모트로 브런치되어있는 것을 모두 보여줘.  
  2. git checkout -b "만들고자하는 local branch" "위에 결과에 연결하고싶은 리모트"  
이는 현재 만들어진 Active상태의 리모트를 local과 연결해주는 명령어.  

자, 이제 해당 local에서 작업을 하고 add, commit, 그리고 push 하면되. 다음은 여러개 commit을 최소화 하는  
머지 커밋에 대해서 써볼꺼야.  



# 브랜치란 무엇인가?  
여기 링크하나 있으니 찾아가보세요  
왜 이걸 올리게 된 이유는, 마스터에서 develop 브랜치를 생성하고 난 뒤, 파일을 추가하면 마스터에서도 똑같이 추가가 되는거야..  
그래서 왜 같이 추가가되나 생각해보았더니 여기서 좀 이해가 되네..  
항상 add commit!  
https://git-scm.com/book/ko/v2/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EB%B8%8C%EB%9E%9C%EC%B9%98%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80  


