## `@classical` DSL Grammar

```
bit_type ::= FuncType(in_ty: BitRegType, out_ty: BitRegType)
           | RevFuncType(in_out_ty: BitRegType)
           | BitRegType(dim: uint)

bit_expr ::= Variable(name: str)
           | Slice(val: bit_expr, lower: uint, upper: uint)
           | BitUnaryNot(val: bit_expr)
           | BitBinaryAnd(left: bit_expr, right: bit_expr)
           | BitBinaryOr(left: bit_expr, right: bit_expr)
           | BitBinaryXor(left: bit_expr, right: bit_expr)
           | BitBinaryRotr(val: bit_expr, amt: bit_expr)
           | BitBinaryRotl(val: bit_expr, amt: bit_expr)
           | BitReduceAnd(val: bit_expr)
           | BitReduceOr(val: bit_expr)
           | BitReduceXor(val: bit_expr)
           | BitConcat(left: bit_expr, right: bit_expr)
           | BitRepeat(val: bit_expr, amt: uint)
           | ModMul(x: uint, j: uint, y: bit_expr, modN: uint)
           | BitLiteral(val: uint, n_bits: uint)

bit_stmt ::= Expr(val: bit_expr)
           | Assign(lhs: str, rhs: bit_expr)
           | UnpackAssign(lhs: str[], rhs: bit_expr)
           | Return(val: bit_expr)

bit_func ::= BitFunctionDef(name: str, args: (bit_type, str)[],
                            ret_type: bit_type, body: bit_stmt[],
                            bool is_rev)
```

## `@qpu` DSL Grammar

```
type ::= FuncType(in_ty: type, out_ty: type)
       | RevFuncType(in_out_ty: type)
       | RegType(elem_ty: reg_kind, dim: uint)
       | UnitType

reg_kind ::= Bit
           | Qubit
           | Basis

expr ::= Variable(name: str)
       | UnitLiteral
       | Adjoint(func: expr)
       | Pipe(lhs: expr, rhs: expr)
       | Measure(b: basis)
       | Discard
       | Tensor(vals: expr[])
       | BasisTranslation(bin: basis, bout: basis)
       | Predicated(then_func: expr, else_func: expr, pred: basis)
       | NonUniformSuperpos(pairs: (double, qlit)[])
       | Conditional(then: expr, else: expr, cond: expr)
       | qlit

qlit ::= ZeroQubit
       | OneQubit
       | QubitTilt(q: qlit, angle_deg: float)
       | UniformSuperpos(q1: qlit, q2: qlit)
       | QubitTensor(qs: qlit[])

vec ::= ZeroVector
      | OneVector
      | PadVector
      | TargetVector
      | VectorTilt(q: qlit, angle_deg: float)
      | UniformVectorSuperpos(q1: qlit, q2: qlit)
      | VectorTensor(qs: qlit[])

basis ::= BasisLiteral(vecs: vec[])
        | EmptyBasisLiteral
        | BasisTensor(bases: basis[])

stmt ::= Expr(val: expr)
       | Assign(lhs: str, rhs: expr)
       | UnpackAssign(lhs: str[], rhs: expr)
       | Return(val: expr)

qpu_func ::= QpuFunctionDef(name: str, args: (type, str)[], ret_type: type,
                            body: stmt[], bool is_rev)

func ::= qpu_func
       | bit_func

prog ::= Program(funcs: func[])
```
