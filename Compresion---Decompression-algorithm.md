Compresion / Decompression algorithms in gdsfmt: **ZLIB** / **LZ4**,
```
library(gdsfmt)

# cteate a GDS file
f <- createfn.gds("test.gds")

set.seed(100)
v <- sample.int(2, 1000000, replace=TRUE) - 1L
table(v)
```
showing:
```
v
     0      1 
499757 500243 
```

```
# commom types
n0 <- add.gdsn(f, "I0", val=v, compress="")
readmode.gdsn(n0)

n1.0 <- add.gdsn(f, "I1.0", val=v, compress="ZIP")
readmode.gdsn(n1.0)

n1.1 <- add.gdsn(f, "I1.1", val=v, compress="ZIP.max")
readmode.gdsn(n1.1)

n2.0 <- add.gdsn(f, "I2.0", val=v, compress="ZIP_RA:16K")
readmode.gdsn(n2.0)

n2.1 <- add.gdsn(f, "I2.1", val=v, compress="ZIP_RA.max:16K")
readmode.gdsn(n2.1)

n3.0 <- add.gdsn(f, "I3.0", val=v, compress="LZ4")
readmode.gdsn(n3.0)

n3.1 <- add.gdsn(f, "I3.1", val=v, compress="LZ4.max")
readmode.gdsn(n3.1)

n4.0 <- add.gdsn(f, "I4.0", val=v, compress="LZ4_RA:16K")
readmode.gdsn(n4.0)

n4.1 <- add.gdsn(f, "I4.1", val=v, compress="LZ4_RA.max:16K")
readmode.gdsn(n4.1)

f

# close the file
closefn.gds(f)
```
showing:
```
+ 	[  ]
|--+ I0	{ Int32 1000000 }
|--+ I1.0	{ Int32 1000000 ZIP(6.28%) }
|--+ I1.1	{ Int32 1000000 ZIP(5.08%) }
|--+ I2.0	{ Int32 1000000 ZIP_RA(6.29%) }
|--+ I2.1	{ Int32 1000000 ZIP_RA(5.42%) }
|--+ I3.0	{ Int32 1000000 LZ4(11.80%) }
|--+ I3.1	{ Int32 1000000 LZ4(7.00%) }
|--+ I4.0	{ Int32 1000000 LZ4_RA(11.83%) }
|--+ I4.1	{ Int32 1000000 LZ4_RA(7.35%) }
```

Check and random access:
```
# cteate a GDS file
(f <- openfn.gds("test.gds"))

n0 <- index.gdsn(f, "I0")
n1.0 <- index.gdsn(f, "I1.0")
n1.1 <- index.gdsn(f, "I1.1")
n2.0 <- index.gdsn(f, "I2.0")
n2.1 <- index.gdsn(f, "I2.1")
n3.0 <- index.gdsn(f, "I3.0")
n3.1 <- index.gdsn(f, "I3.1")
n4.0 <- index.gdsn(f, "I4.0")
n4.1 <- index.gdsn(f, "I4.1")

z0 <- read.gdsn(n0)
z1.0 <- read.gdsn(n1.0)
z1.1 <- read.gdsn(n1.1)
z2.0 <- read.gdsn(n2.0)
z2.1 <- read.gdsn(n2.1)
z3.0 <- read.gdsn(n3.0)
z3.1 <- read.gdsn(n3.1)
z4.0 <- read.gdsn(n4.0)
z4.1 <- read.gdsn(n4.1)

all(z0 == z1.0)
all(z0 == z1.1)
all(z0 == z2.0)
all(z0 == z2.1)
all(z0 == z3.0)
all(z0 == z3.1)
all(z0 == z4.0)
all(z0 == z4.1)
```
Random access:
```
X
```