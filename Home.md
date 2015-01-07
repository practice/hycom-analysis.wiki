HYCOM 데이터를 분석하면서 기록한 것들입니다.

* [[메타 정보]]
* [[값 범위]]
* [[파일 경로]]
* [[데이터 추출]]

우리의 경우는 Depth가 0,30m,50m,100m인 것들만 필요함.

```
Depth[0]=0,
Depth[3]=30 
Depth[4]=50,
Depth[6]=100

원래 내용은
Depth[0]=0 
Depth[1]=10 
Depth[2]=20 
Depth[3]=30 
Depth[4]=50 
Depth[5]=75 
Depth[6]=100 
Depth[7]=125 
Depth[8]=150 
Depth[9]=200 
Depth[10]=250 
Depth[11]=300 
Depth[12]=400 
Depth[13]=500 
Depth[14]=600 
Depth[15]=700 
Depth[16]=800 
Depth[17]=900 
Depth[18]=1000 
Depth[19]=1100 
Depth[20]=1200 
Depth[21]=1300 
Depth[22]=1400 
Depth[23]=1500 
Depth[24]=1750 
Depth[25]=2000 
Depth[26]=2500 
Depth[27]=3000 
Depth[28]=3500 
Depth[29]=4000 
Depth[30]=4500 
Depth[31]=5000 
Depth[32]=5500 
```

수협 해구도에 나오는 한국의 해구들의 위경도 경계
```
lat > 24.375 && lat < 46.125
lng > 118.875 && lng < 140.125
```

HYCOM 데이터를 다 받고 분석해도 되지만 워낙 사이즈가 크기 때문에 아래 URL에서 원하는 부분만 추출해도 됨.

```
http://tds.hycom.org/thredds/dodsC/datasets/GLBa0.08/expt_91.1/2014/temp/archv.2014_095_00_3zt.nc.html
```

아래와 같이 파라미터를 주면 된다.

```
MT: 0:1:0
Depth: 0:2:6
Y: 1819:1:2155 —> 0-336
X: 559:1:824 —> 0-265
```
'시작값:step:종료값’의 의미인 듯.

