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

