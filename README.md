# portfolio
파이썬을 활용한 데이터 가공, 크롤링 및 다양한 업무 자동화 프로젝트 저장소입니다.

# 모듈 불러오기
import pandas as pd 
import seaborn as sns 
import matplotlib.pyplot as plt

# 데이터 불러오기 
df = pd.read_csv(r'C:\python_study\datasets\apt.csv', encoding = 'cp949')
# c드라이브 안에 있는 파이썬스터디 폴더 안에 데이터셋 폴더 안에 아파트 파일 
# r : 이 주소창에 있는 글자들을 아무 오해 하지말고 읽어줘(raw)
# 특수 기능 작동 방지( 예 : \n, \t 등)
"""
df['가격'].str.replace(',','').astype(int)
"""
df['가격'] = df['가격'].str.replace(',','').astype(int)
# print(df)

"""
df.info() # 기본 정보 확인
print(df.columns) # 칼럼명 확인
"""

# 부산광역시 아파트 정보 불러오기
"""
busan_df = df[df['시군구'] == ['부산광역시']]
"""
# print(busan_df()) # (괄호)는 함수(명령어)에만 붙임
# print(busan_df)

df = df[df['시군구'].str.contains('부산광역시 부산진구')]
시군구 = df['시군구']
print(시군구.head())

# print(df)
# 부산 비싼 아파트 나열
부산_부자아파트 = df.sort_values(by ='가격', ascending = False)

# print(부산_부자아파트)

# 1억 이상, 3억 이하 조건으로 데이터 추출해서 변수에 담기
중간급_아파트 = df[(df['가격'] >= 10000) & (df['가격'] <= 30000)]


print(중간급_아파트.head())

# '중간급_아파트' 데이터를 엑셀 파일로 컴퓨터에 자동 저장
중간급_아파트.to_excel('부산진구_실속아파트.xlsx', index=False)
