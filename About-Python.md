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

  - **리스트들을 데이터프레임으로 변환**: 

    a= [1,2,3,4,5,6]
    b= ['A','A','B','B','C','C']

    file_data = pd.DataFrame({
        'col1':a,
        'col2':b
     })

## About Series 
   **Series Indexing** 
   - sr[0] : 대괄호 안에 숫자 하나만 있으면 첫번째 인덱스의 값을 출력한다.
   - sr[인덱스] : 대괄호 안에 인덱스 이름이 있으면 그 인덱스의 값을 출력한다.
   - sr[[0/인덱스]] : 대괄호 안에 대괄호에 인덱스 값이나 이름에 있으면 인덱스와 인덱스 값이 같이 출력된다.
   
   **Series의 이름과 인덱스의 이름 정하기**
   - sr.name= 'name' 
   - sr.index.name = 'index_name' 


