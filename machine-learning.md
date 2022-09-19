## ML 모델 생성하는 법 
- dt_clf = DecisionTreeClassifier(random_state = 11)

## 학습 수행 
- dt_clf.fit(X_train,y_train)

## 예측 수행
pred = dt.clf.predict(X_test)

from sklearn.metrics import accuracy_score
print("예측 정확도: {0:.4f}".format(accuracy_score(y_test,pred))) # y_test : 실제 , pred : 예측

### Estimator이란,
- 사이킷런은 매우 많은 유형의 Classifier와 Regressor 클래스를 제공합니다. 이들을 합쳐서 Estimator 클래스라 부릅니다. 즉, 지도학습의 모든 알고리즘을 구현한 클래스를 통칭해서 Estimator라고 부릅니다. 당연히 Estimator 클래스는 fit() 과 predict()를 내부에서 구현하고 있습니다. 

## 사이킷런의 중요 모듈:
- 피처 처리 
   - sklearn.preprocessing
   - sklearn.feature_selection

## 학습/테스트 데이터 세트 분리 :
- random state 파라미터: 호출할 때 마다 동일한 학습/테스트용 데이터 세트를 생성하기 위해 주어지는 난수 값입니다. train_test_split()는 호출 시 무작위로
데이터를 분리하므로 random_state를 지정해주지 않으면 수행할 때마다 다른 학습/테스트 용 데이터를 생성합니다.


## 교차 검증:
  - 교차 검증이란, 과적합이 생기는 것을 최대한 줄이기 위해 사용. 교차 검증은 데이터 편중을 막기 위해서 별도의 여러 세트로 구성된 학습 데이터 세트와 검증 데이터
    세트에서 학습과 평가를 수행하는 것.

### K 폴드 교차 검증:
    - K개의 데이터 폴드 세트를 만들어서 K번만큼 각 폴드 세트에 학습과 검증 평가를 반복적으로 수행하는 방법


`import numpy as np`
`from sklearn.model_selection import cross_val_score`
`scores = cross_val_score(rf_clf, X, y, scoring='accuracy',cv=5)`
`print('정확도:',np.round(scores,4))`
`print('평균 정확도:',round(np.mean(scores),4))`



    - Unbalanced data일 경우에는 : stratified fold를 사용해야함. 대신 회기 모델에서는 사용이 힘듬, 왜냐하면 값을 예측해야하니깐  

## GridSearchcv: 
하이퍼 파라미터: 분석가가 모델의 성능을 최적으로 개선하기 위해서 정의하는 규제 
 
