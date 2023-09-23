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

module MK(x=0, y=0, z=0) {children(); mirror( is_list(x)? x : [x, y, z]) children();} 
module MKx() MK([1, 0, 0]) children(); 
module MKy() MK([0, 1, 0]) children(); 
module MKz() MK([0, 0, 1]) children(); 

module S(x=1, y=undef, z=undef){ scale(x[0]==undef?[x, y?y:x, z?z:y?1:x]:x) children();}
module Sx(x=1){scale([x, 1, 1]) children();}
module Sy(y=1){scale([1, y, 1]) children();}
module Sz(z=1){scale([1, 1, z]) children();}

module Skew(x=0, y=0, z=0, a=0, b=0, c=0)
  multmatrix([[1, a, x], [b, 1, y], [z, c, 1]]) children(); 
module skew(x=0, y=0, z=0, a=0, b=0, c=0) 
  Skew(x, y, z, a, b, c) children();
module SkX(x=0) Skew(x=x) children();
module SkY(y=0) Skew(y=y) children();
module SkZ(z=0) Skew(z=z) children();
module SkewX(x=0) Skew(x=x) children();
module SkewY(y=0) Skew(y=y) children();
module SkewZ(z=0) Skew(z=z) children();

module LiEx(h=1, tw = 0, sl = 20, sc = 1, C=true) linear_extrude(height=h, twist = tw, slices = sl, scale = sc, center=C) children();
```




