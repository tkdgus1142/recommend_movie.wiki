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

    #네이버id리스트 파일 오픈
    f=copen('naverReviewId.txt','r','utf-8')
    #네이버 영화 사이트에서 제목 평점 수집
        html = urllib2.urlopen('http://movie.naver.com/movie/point/af/list.nhn?
    st=nickname&sword='+i.replace('\n','')+'&target=after')
        soup = BeautifulSoup(html.read(), 'html.parser')
        title = soup.find_all('td',class_='title')
        score = soup.find_all('td',class_='point')
    #결과저장
    with open('reviewData.txt','wb') as p:
        pickle.dump(result,p)
            f.close()

영화추천

    #사용자 데이터 입력
    num=raw_input("몇개의 영화를 입력하시겠습니까?\n")
        for i in range(0,int(num)):
            mName = raw_input("Name: ")
            mScore = raw_input("Score : ")
            name.append(unicode(mName, 'utf-8'))
            score.append(unicode(mScore))
    #크롤링한 데이터를 가져와 사용자 데이터와 매칭
    f = open('reviewData.txt', 'rb')
        a = pickle.load(f) #저장된 데이터
        mName = search.name
        for key, value in a.items():
                b = value
            for i in b.keys():
                if i in mName:
                    search.score_list.append(b)
코사인 유사도 계산

## 참고문서
[Jump to python] (https://wikidocs.net/book/1)