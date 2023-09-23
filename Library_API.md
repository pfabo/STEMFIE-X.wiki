## beams.scad

```
BU_cube(size);
beam_block(size, holes, center);
beam_cross(lengths, holes);
```

## braces.scad
```
brace(size, h, holes);
brace_cross(lengths, h);
brace_arc(r, angle, h, holes);     
brace_plate(size, h, holes);
```

## holes.scad
```
hole(depth, center);
hole_grid(size, l);
hole_list(list, l);    
hole_slot(length);
```

## common.scad

BU Transformations

```
BU_T(x, y, z);    BU_T([x, y, z]);
BU_TK(x, y, z);   BU_TK([x, y, z]);
BU_Tx(x);         BU_Ty(y);           BU_Tz(z);
BU_TKx(x);        BU_TKy(y);          BU_TKz(z);
BU_slot(length);
```
Euclidean Transformations

```
T(x, y, z);
Tx(x);             Ty(y);             Tz(z);
TK(x, y, z);
TKx(x);            TKy(y);            TKz(z);
R(x, y, z); 
Rx(x);             Ry(y);             Rz(z);
M(x, y, z); 
Mx();              My();              Mz(); 
RK(x, y, z)
RKx(x);            RKy(y);            RKz(z); 
MK(x, y, z);
MKx();             MKy();             MKz(); 
S(x, y, z);
Sx(x);             Sy(y);             Sz(z);
Skew(x, y, z, a, b, c)
SkX(x);            SkY(y);            SkZ(z); 
SkewX(x);          SkewY(y);          SkewZ(z);
LiEx(h, tw, sl, sc, C);
```
Booleans operations

```
D();
U();
I();
```
Operations with cycles

```
rotN(r, N, offs, M);
forN(r, N, offs, M);
forX(dx, N);       forY(dy, N);           forZ(dz, N);
forXY(dx, N, dy, M);
```

## primitives.scad

2D primitives
```
Sq(x = 10, y = undef, center = true);
Ci(r = 10, d=undef);
CiH(r = 10, w = 0, d=undef);
CiS(r = 10, w1 = 0, w2 = 90, d=undef);

```
3D primitives
```
Cy(r = undef, h = 1, C = true, r1 = undef, r2=undef, d=undef, d1=undef, d2=undef);
Cu(x = 10, y = undef, z = undef, C = true);
CuR(x = 10, y = undef, z = undef, r = 0, C = true);
CyR(r = 10, h=10, r_=1, d = undef, r1=undef, r2=undef, d1 = undef, d2 = undef, C=false); 
```


