HYCOM 데이터를 분석하면서 기록한 것들입니다.

메타 정보
```
shawn@qa:~/miraeclimate/hycom$ ncks -m archv.2013_001_00_3zt.nc 
Date: type NC_DOUBLE, 1 dimension, 4 attributes, chunked? no, compressed? no, packed? no
Date size (RAM) = 1*sizeof(NC_DOUBLE) = 1*8 = 8 bytes
Date dimension 0: MT, size = 1 NC_DOUBLE (Record coordinate is MT)
Date attribute 0: long_name, size = 4 NC_CHAR, value = date
Date attribute 1: units, size = 16 NC_CHAR, value = day as %Y%m%d.%f
Date attribute 2: C_format, size = 6 NC_CHAR, value = %13.4f
Date attribute 3: FORTRAN_format, size = 7 NC_CHAR, value = (f13.4)

Depth: type NC_FLOAT, 1 dimension, 4 attributes, chunked? no, compressed? no, packed? no
Depth size (RAM) = 33*sizeof(NC_FLOAT) = 33*4 = 132 bytes
Depth dimension 0: Depth, size = 33 NC_FLOAT (Coordinate is Depth)
Depth attribute 0: standard_name, size = 5 NC_CHAR, value = depth
Depth attribute 1: units, size = 1 NC_CHAR, value = m
Depth attribute 2: positive, size = 4 NC_CHAR, value = down
Depth attribute 3: axis, size = 1 NC_CHAR, value = Z

Latitude: type NC_FLOAT, 2 dimensions, 2 attributes, chunked? no, compressed? no, packed? no
Latitude size (RAM) = 3298*4500*sizeof(NC_FLOAT) = 14841000*4 = 59364000 bytes
Latitude dimension 0: Y, size = 3298 NC_INT (Coordinate is Y)
Latitude dimension 1: X, size = 4500 NC_INT (Coordinate is X)
Latitude attribute 0: standard_name, size = 8 NC_CHAR, value = latitude
Latitude attribute 1: units, size = 13 NC_CHAR, value = degrees_north

Longitude: type NC_FLOAT, 2 dimensions, 3 attributes, chunked? no, compressed? no, packed? no
Longitude size (RAM) = 3298*4500*sizeof(NC_FLOAT) = 14841000*4 = 59364000 bytes
Longitude dimension 0: Y, size = 3298 NC_INT (Coordinate is Y)
Longitude dimension 1: X, size = 4500 NC_INT (Coordinate is X)
Longitude attribute 0: standard_name, size = 9 NC_CHAR, value = longitude
Longitude attribute 1: units, size = 12 NC_CHAR, value = degrees_east
Longitude attribute 2: modulo, size = 11 NC_CHAR, value = 360 degrees

MT: type NC_DOUBLE, 1 dimension, 4 attributes, chunked? no, compressed? no, packed? no
MT size (RAM) = 1*sizeof(NC_DOUBLE) = 1*8 = 8 bytes
MT dimension 0: MT, size = 1 NC_DOUBLE (Record coordinate is MT)
MT attribute 0: long_name, size = 4 NC_CHAR, value = time
MT attribute 1: units, size = 30 NC_CHAR, value = days since 1900-12-31 00:00:00
MT attribute 2: calendar, size = 8 NC_CHAR, value = standard
MT attribute 3: axis, size = 1 NC_CHAR, value = T

X: type NC_INT, 1 dimension, 2 attributes, chunked? no, compressed? no, packed? no
X size (RAM) = 4500*sizeof(NC_INT) = 4500*4 = 18000 bytes
X dimension 0: X, size = 4500 NC_INT (Coordinate is X)
X attribute 0: point_spacing, size = 4 NC_CHAR, value = even
X attribute 1: axis, size = 1 NC_CHAR, value = X

Y: type NC_INT, 1 dimension, 2 attributes, chunked? no, compressed? no, packed? no
Y size (RAM) = 3298*sizeof(NC_INT) = 3298*4 = 13192 bytes
Y dimension 0: Y, size = 3298 NC_INT (Coordinate is Y)
Y attribute 0: point_spacing, size = 4 NC_CHAR, value = even
Y attribute 1: axis, size = 1 NC_CHAR, value = Y

temperature: type NC_FLOAT, 4 dimensions, 6 attributes, chunked? no, compressed? no, packed? no
temperature size (RAM) = 1*33*3298*4500*sizeof(NC_FLOAT) = 489753000*4 = 1959012000 bytes
temperature dimension 0: MT, size = 1 NC_DOUBLE (Record coordinate is MT)
temperature dimension 1: Depth, size = 33 NC_FLOAT (Coordinate is Depth)
temperature dimension 2: Y, size = 3298 NC_INT (Coordinate is Y)
temperature dimension 3: X, size = 4500 NC_INT (Coordinate is X)
temperature attribute 0: coordinates, size = 23 NC_CHAR, value = Longitude Latitude Date
temperature attribute 1: standard_name, size = 31 NC_CHAR, value = sea_water_potential_temperature
temperature attribute 2: units, size = 4 NC_CHAR, value = degC
temperature attribute 3: _FillValue, size = 1 NC_FLOAT, value = 1.26765e+3
temperature attribute 4: valid_range, size = 2 NC_FLOAT, value = -7.2805, 34.8668
temperature attribute 5: long_name, size = 14 NC_CHAR, value =   temp [90.9H]
```

패턴의 경계값들을 찍어 본 것들.
```
MT[0]=40909 Date[0]=20130101
MT[0]=40909 Date[0]=20130101

Depth[0]=0
....
Depth[32]=5500

Y[0]=1 X[0]=1 Latitude[0]=-78.64
Y[3297]=3298 X[4499]=4500 Latitude[14840999]=47.0419

Y[0]=1 X[0]=1 Longitude[0]=74.16
Y[3297]=3298 X[4499]=4500 Longitude[14840999]=794.12

MT[0]=40909
MT[0]=40909

X[0]=1
X[4499]=4500

Y[0]=1
Y[3297]=3298

MT[0]=40909 Depth[0]=0 Y[0]=1 X[0]=1 temperature[0]=_
MT[0]=40909 Depth[32]=5500 Y[3297]=3298 X[4499]=4500 temperature[489752999]=_

Process finished with exit code 0
```

우리의 경우는 Depth가 0,50m,100m인 것들만 필요함.

```
Depth[0]=0,
Depth[4]=50,
Depth[6]=100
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



