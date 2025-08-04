## `@classical` DSL Grammar

```
bit_type ::= BitRegType(dim: uint)

bit_unary_op ::= Not

bit_binary_op ::= And
                | Or
                | Xor

bit_rotate_op ::= Rotr
                | Rotl

bit_expr ::= Variable(name: str)
           | Slice(val: bit_expr, lower: uint, upper: uint)
           | UnaryOp(op: bit_unary_op, val: bit_expr)
           | BinaryOp(op: bit_binary_op, left: bit_expr, right: bit_expr)
           | ReduceOp(op: bit_binary_op, val: bit_expr)
           | RotateOp(op: bit_rotate_op, val: bit_expr, amt: bit_expr)
           | Concat(left: bit_expr, right: bit_expr)
           | Repeat(val: bit_expr, amt: uint)
           | ModMul(x: uint, j: uint, y: bit_expr, modN: uint)
           | BitLiteral(val: big_uint, n_bits: uint)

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
       | ClassicalFuncType(in_dim: uint, out_dim: uint)
       | ClassicalRevFuncType(in_out_dim: uint)
       | RegType(elem_ty: reg_kind, dim: uint)
       | TupleType(tys: type[])
       | UnitType

reg_kind ::= Bit
           | Qubit
           | Basis

embed_kind ::= Sign
             | Xor
             | InPlace

expr ::= Variable(name: str)
       | UnitLiteral
       | EmbedClassical(func_name: str, embed_kind: embed_kind)
       | Adjoint(func: expr)
       | Pipe(lhs: expr, rhs: expr)
       | Measure(b: basis)
       | Discard
       | Tensor(vals: expr[])
       | BasisTranslation(bin: basis, bout: basis)
       | Predicated(then_func: expr, else_func: expr, pred: basis)
       | NonUniformSuperpos(pairs: (double, qlit)[])
       | Conditional(then: expr, else: expr, cond: expr)
       | BitLiteral(val: big_uint, n_bits: uint)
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
      | VectorTilt(q: vec, angle_deg: float)
      | UniformVectorSuperpos(q1: vec, q2: vec)
      | VectorTensor(qs: vec[])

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
