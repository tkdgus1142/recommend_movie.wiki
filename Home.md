--------
# 영화추천시스템
## 개요
* 사용자의 선호도를 이용하여 영화를 쉽게 찾을 수 있는 시스템이 필요
* 여러 영화에 대해 사람들이 별점을 부여한 데이터를 가지고 영화를 추천해주는 시스템
* 내가 본 영화에 대해 평점을 달아주고 그 평점에 대해 유사도를 확인
## 개발환경
* Python 2.7
* bs4
* pickle
* numpy
## 구현
크롤링
* bs4의 BeautifulSoup를 이용
    -크롤링 코드-
    f=copen('naverReviewId.txt','r','utf-8')
    result={}
    count=1
    for i in f.readlines():
        temp={}
        t=[]
        index=0
        count+=1
        if count%50==0:
            print count
        html = urllib2.urlopen('http://movie.naver.com/movie/point/af/list.nhn?
    st=nickname&sword='+i.replace('\n','')+'&target=after')
        soup = BeautifulSoup(html.read(), 'html.parser')
        title = soup.find_all('td',class_='title')
        score = soup.find_all('td',class_='point')
        for j in title:
            t.append(j.find(class_='movie').getText().replace('\r\n',''))
        for j in score:
            temp[t[index]]=j.getText()
            index+=1
        result[i]=temp
    print result
    with open('reviewData.txt','wb') as p:
        pickle.dump(result,p)
            f.close()