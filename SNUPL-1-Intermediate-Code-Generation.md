# Three Address Code 만들기
## Scope
cb
* [x] CAstScope

## Statement
cb, next
* [x] CAstStatAssign
* [x] CAstStatCall
* [x] CAstStatIf
* [x] CAstStatReturn
* [x] CAstStatWhile

## Expression
cb | cb, ltrue, lfalse  
ltrue, lfalse가 있는 이유는 && 나  || 같은 것이 short circuit evaluation 라서?
* [ ] CAstFunctionCall
* [x] CAstBinaryOp
* [x] CAstSpecialOp
* [x] CAstUnaryOp
* [ ] CAstConstant
* [ ] CAstDesignator
* [ ] CAstArrayDesignator
* [ ] CAstStringConstant

