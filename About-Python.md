# Pandas

판다스는 구조화된 데이터 형식을 제공합니다. 

  - Series 는 1차원 배열
  - Dataframe 은 2차원 배열

Series 와 Dataframe 은 판다스의 대표적인 클래스이며 내장 함수를 포함한다.

Series는 인덱스와 1대1 대응을 하고 Dataframe은 딕셔너리와 비슷한 구조를 가지고 있습니다. 


## 데이터 타입 변환

  - **딕셔너리를 시리즈로 변환**:  
  
    dict = {'a': 1, 'b': 2, 'c': 3, 'd': 4}   # key는 시리즈 인덱스가 되고 value는 값이 된다.
    sr  = pd.Series(dict)
  
  - **리스트를 시리즈로 변환**:

    li = [1,2,3,4]
    sr = pd.Series(li, index= list('abcd'))   # 인덱스가 필요하기 때문에 추가로 index = 해서 정의해야 한다. 

  - **튜플을 시리즈로 변환**:

    tup = (1,2,3,4)
    sr = pd.Series(tup, index= ['a','b','c','d'])  #  인덱스가 필요하기 때문에 추가로 index = 해서 정의해야 한다. 

  - **데이터프레임을 배열로 변환**:

    ar = df.values

    ! 참고로 값만 받고 싶으면 .values 인덱스만 받고 싶으면 .index 를 사용하면 된다.

  - **배열을 리스트 변환**:

    li = ar.tolist()

  - **데이터프레임을 딕셔너리로 변환**:

    dict = df.to_dict('list')

  - **리스트/ 배열을 데이터프레임으로 변환**: 

    a= [1,2,3,4,5,6]
    b= ['A','A','B','B','C','C']

    file_data = pd.DataFrame({
        'col1':a,
        'col2':b
     })

    -- Numpy 배열일 경우 

    file_data = pd.DataFrame({
        'col1':np.array([1,2,3]),
        'col2':np.array(['a','b','c'])
     })

## About Series 
   **Series Indexing** 
   - sr[0] : 대괄호 안에 숫자 하나만 있으면 첫번째 인덱스의 값을 출력한다.
   - sr[인덱스] : 대괄호 안에 인덱스 이름이 있으면 그 인덱스의 값을 출력한다.
   - sr[[0 or 인덱스]] : 대괄호 안에 대괄호에 인덱스 값이나 이름에 있으면 인덱스와 인덱스 값이 같이 출력된다.
   
   **Series의 이름과 인덱스의 이름 정하기**
   - sr.name= 'name' 
   - sr.index.name = 'index_name' 

## About Null / None (Numpy의 nan)

   - 예를 들어 sr 라는 시리즈에 있는 Atlas 인덱스의 값을 None으로 바꾸고 싶다면?
     
     sr.Atlas = np.nan

   - null 값들을 세보고 싶다면?
     sr.isnull()    # sr.isnull().sum() 으로 총 null 개수를 구할 수 있다. 

# Dataframe

   - 2 차원 배열 
   - 열은 각각 시리즈 객체
   - 데이터 프레임은 여러개의 열 벡터들이 같은 행 인덱스 기준으로 줄지어 결합된 2차원 백터 또는 행렬이다.
   - 선형대수학에서 열 벡터(m x 1 행렬)는 m 원소들의 단일 열 행렬
   - 행 벡터(1 x m 행렬)은 m원소들의 단일 행 행렬


    **데이터프레임 내용 크기, 정보, 통계 확인법 **
      - df.shape : 데이터프레임의 총 행과 열의 수를 볼수 있다 
      - df.describe() : 데이터프레임의 통계 요약본
      - df.info()  : 데이터프레임의 데이터타입과 null 값의 여부 
     

   **randint 으로 만들어진 배열을 데이터프레임으로 변환**

  ``np.random.seed(0)
  data = np.random.randint(1,101, size=(3,3)) # size에서 배열을 2차원 배열로 지정할 수 있다. ``

  ``df = pd.DataFrame(data, columns= ['a','b','c'], index=['d','e','f'])``

   **DataFrame Indexing**

   - .loc[] : 이름 인덱싱
   - .iloc[] : 정수 인덱싱

   대괄호 안에 숫자/ 이름 하나만 있을 경우, 행으로 해석한다. 순서는 :  [행,열]


   `df1.loc['2018-07','Start':'Low']`  # 열: 2018-07 ; 행: 'Start' 에서 'Low'


## 데이터프레임 내보내기/읽어오기

   ``df.to_csv('path here' , index = None)``
    
     df.to_pickle( ... )

     df.to_json( ... )

   ``df = pd.read_csv('path here')``

## 데이터프레임 열 삭제 

   ``df.drop('col name', axis= 1)``
  
   ! 보통 axis 가 1이면 열을 의미하고 0이면 행을 의미한다. 하지만 .drop 을 이용해서 데이터프레임 행 삭제를 할 경우,

   df.drop([행 인덱스]) 를 사용한다. 

## 데이터프레임 null 값 삭제

   df.dropna() 를 이용하여 데이터프레임 안에 null 값들을 삭제해준다. 단 열이나 행 중 하나가 전체 삭제되는 것을 의미한다.

## 데이터프레임 열/인덱스 이름 수정 

  df.rename(columns={'기존 이름':'새 이름', '기존 이름2':'새 이름2'}, index ={'기존 인덱스':'새 인덱스', '기존 인덱스':'새 인덱스'} , inplace = True)
  
  ! inplace = True 를 사용해여 기존 데이터프레임이 업데이트 될 수 있다. 

## 데이터프레임 정렬
  
  **인덱스 정렬 **
  df.sort_index() # default는 올림차순

  **특정 열로 정렬** 
  df.sort_values(by='열 이름', ascending= False) # descending 내림차

## 데이터프레임 전치 (Transpose)

  df.transpose()으로 행과 열의 위치가 바뀐다.


## 데이터프레임 특정 열의 값 빈도수 

   df.열이름.value_counts()


## 데이터프레임 인덱스 세팅하기 

  df.set_index('인덱스로 지정할 열이름',inplace=True)


## 데이터프레임 특정 열의 unique 값들 출력

  df.열이름.unique() 

## 데이터프레임에 있는 null 값을 그 주위 값으로 채우기

   **.fillna()**
   
     누락 데이터의 앞의 값으로 대체
     df_t.embarked.fillna(method='ffill',inplace=True)

## .replace() 을 사용하여 특정 값들을 다른 값으로 변환할 수 있다.

     df.replace([0, 1, 2, 3], 4)  # 0,1,2,3 값들을 전부 4로 바꾼다. 


## .pipe()

**   The pipe() method allows you to apply one or more functions to the DataFrame object.**

`import pandas as pd`

`def change_age(x):`
  `x["age"]=[10, 20, 30]`
  `return x`

`df.pipe(change_age)`


## .duplicated() 을 이용하여 중복 되는 값을 Boolean 값 True 로 출력한다.
   
   ! df.drop_duplicates() 으로 데이터프레임 안에 중복된 모든 행들을 삭제한다. 

     특정 컬럼에서만 이루워지길 원하는 경우에는, df.column_name.drop_duplicates()
     여러 컬럼일 경우, 괄호 안에 subset=['column1','column2']

## 컬럼 데이터 타입 변환
   
   df.column1= df.column1.astype('원하는 데이터 타입')
   df.column1.dtypes 으로 데이터 타입 확인이 가능하다.

***


# 연산 

## Series간 연산 

 ` sr1 = pd.Series({'a':1, 'b':2, 'c':3, 'd':4})`
  `sr2 = pd.Series({'a':5, 'b':6, 'c':7, 'd':8})`
  
  시리즈 연산을 하게 되면 같은 인덱스에 있는 값끼리 계산하게 된다. 

## Series간 연산 (Broadcasting)

  배열의 크기가 달라도 연산이 가능하다. 

  [[ 0.  1.  2.  3.] 
   [ 4.  5.  6.  7.]      -  [0. 1. 2. 3.]  = ? 
   [ 8.  9. 10. 11.]] 


   1차원 배열이 2차원 배열의 각 행마다 연산이 적용된다. 답은:

   array([[0., 0., 0., 0.],
         [4., 4., 4., 4.],
         [8., 8., 8., 8.]])

## 데이터프레임과 Series 사이 연산
    
   위와 비슷하게 실행된다. (행을 기준으로 연산)

## Map, Apply, Applymap 

커스텀 함수(custom function)를 DataFrame에 적용하려면 map함수, apply함수, applymap함수를 사용

**map함수** : DataFrame 타입이 아니라, 반드시 Series 타입에서만 사용

**apply함수** : 커스텀 함수를 사용하기 위해 DataFrame에서 복수 개의 컬럼이 필요하다면, apply함수를 사용

**applymap함수** : DataFrame 클래스의 함수이긴 하나, 위의 apply함수처럼 각 row(axis=1)나 각 column(axis=0)별로 작동하는 함수가 아니라, 각 요소(element)별로 작동
마치 선형대수에서 벡터에 스칼라를 연산하면, 벡터의 요소 하나하나에 해당 연산을 해주는 것처럼(elementwise) 적용하는 DataFrame의 각 요소마다 커스텀 함수(반드시 Single vaule를 반환하는)를 수행한다고 보면 된다. applymap에 인자로 전달하는 커스텀 함수가 Single value로부터 Single value를 반환한다는 점이 중요하다.

`format = lambda x: '%.2f' %x`

`frame.applymap(format)`
  

`frame['e'].map(format) # map을 활용하여 column e 에다 함수를 적용한다. `

***

## 범주화 

   예시) titanic 데이터셋에서 age 컬럼을 범주화한다. 

`def get_category(x):`

    `cat = ''`

    `if x <20:`

        `cat = 'child'`

    `elif x < 30:`

        `cat = 'Young Adult'`

    `elif x < 50:`

        `cat = 'Adult'`

    `else:`

        `cat = 'Elderly'`

    `return cat`


`df['age_class'] = df.age.apply(lambda x:get_category(x))`

## Group by

    class 열 기준으로 묶는다 

`    grouped = df.groupby(['열이름'])`

     ! 여러 컬럼으로도 groupby 를 할 수 있다. 


    그룹 지은 grouped에 연산 메서드를 작용해서 그룹별 예) 평균값 을 구할 수 있다. 

`    average = grouped.mean()`

    `max = grouped.max()`


    ! 특정 그룹만을 선택해서 새 데이터프레임으로 저장할 수 있다. 

   `   group_x = groupbyobject.get_group('클래스')`

       group_x = groupbyobject.get_group(('클래스1','클래스2'))



    ! 여러 함수 및 연산을 동시에 적용하고 싶은 경우, .agg() 함수를 사용한다. (함수 매핑)

     ` groupbyobject.agg(['연산1','연산2']) `


      각 열마다 다른 연산을 적용하고 싶은 경우, 
      groupbyobject.agg({'열이름':'연산1', '열이름2':연산2})


      groupby한 결과에 filter란 조건 함수를 적용해서 필터링할 수 있다. 
      groupbyobject.filter(lambda x : len(x) > 200)  # group by 한 객체들 중에서 길이가 200이 넘는 객체들만 

     
## Pivot Table

      pd.pivot_table(df, 
                     index=  ,
                     columns=   ,
                     values=     ,
                     aggfunc=     )


    
***


# 날짜 

**Python, Numpy, Pandas 날짜 타입 비교 및 정리** 

Python 날짜 타입: 날짜(date)와 날짜시간(datetime)으로 클래스 분화가 되어있는게 특징

Numpy와 Pandas 에서는 Timestamp 그리고 Datetime64 가 지원이 된다. 한 클래스로 날짜, 시간, 날짜시간을 알아볼 수 있다. 

날짜, 시간 타입은 일반적인 정수, 실수끼리 연산할 때와 달리 단위를 가지고 있는 점 때문에 시간의 차이를 저장하는 별도의 클래스가 있다는 특징. 이를 timedelta(타임델타)라고 하는데, 날짜, 시간은 특정 시점의 시각을 표시하는 용도이고(2021년 3월 16일), 타임델타는 기간 또는 시간 차이를 표시하는 용도(5일)

## 날짜 변환

**Timestamp 에서 str으로 변환하기**

`   import time `

   `time.time() # float `

   `str(time.time()) # 문자열로 변환`

**Timestamp 에서 datetime으로 변환하기**
 
    `datetime.fromtimestamp(t)`

**Datetime에서 str으로 변환하기** 

`   from datetime import datetime`


   `t = datetime.now() # 현재 날짜와 시간을 가져온다`


   `str_t = t.strftime('%Y%m%d %H:%S:%S') #strftime 은 time from str 이란 의미이다 `


**str에서 datetime으로 변환하기 **

`    s = '2021-07-20 11:13:58'`


    `t_str = datetime.strptime(s,'%Y-%m-%d %H:%M:%S') #strptime은 str parsing to time 이란 의미이다`



**datetime에서 timestamp으로 변환하기 **

`     d = datetime.today()`

     `timestamp = time.mktime(d.timetuple())`

## 특정요일 구하기
import datetime


`def get_yoil(y,m,d):`


    `days = ['MON','TUE','WED','THU','FRI','SAT','SUN']`


    `return days[datetime.date(y,m,d).weekday()]`


`get_yoil(2022,6,30)`

### 데이터프레임 안에 문자열로된 날짜를 DATETIME 형식으로 변환하기 

    df['New_Date'] = pd.to_datetime(df['Date'])


### DATETIME 에서 YEAR, MONTH, DAY 만 출력하기

   df['Year'] = df['Date'].dt.year


   df['Month'] = df['Date'].dt.month


   df['Day'] = df['Date'].dt.day

### pd.date_range(start='2020-10-01', end='2020-10-20',periods=5) 날짜 범위를 출력할 수 있다. periods는 출력할 날짜 수 
    
    ! date_range( freq= ) 에서 예를들어 원하는 특정 요일이나 시간 단위로 출력이 가능하다. 

      pd.date_range('2000-01-01','2000-01-03 23:59', freq='4h')  # 정해진 날짜 범위내 4시간씩 차이로 출력



***
아직 미완성!!
import numpy as np
count, bin_dividers = np.histogram(auto_df.horsepower, bins=3)   