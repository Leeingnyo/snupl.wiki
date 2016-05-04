# 설명

GetType과 TypeCheck 함수들을 만들어야 한다. 

ASTNode 클래스 다이어그램에서 모든 leaf node에 해당되는 클래스의 함수들을 만들어야 한다.
그 이유는 실제로 만들어지는 node들은 leaf node들이기 때문이다. (CAstDesignator 제외)

만약 어느 로직이 공통적으로 들어가는 경우이면 parent node에도 코딩하는게 좋다. 예) CAstScope

# 주의할 점

* Array Assignment를 허용할지.
* Null type은 타입이 없는 것, NULL은 invalid type
* 체크해야 되는 것들의 목록
  * the types of the operands in expressions
  * the types of the LHS and RHS in assignments
  * the types of procedure/function arguments
  * the number of procedure/function arguments
  * catch invalid constants
* GetType은 밑의 클래스들만 구현하면 된다.
  * [x] CAstBinaryOp
  * [x] CAstUnaryOp
  * [ ] CAstSpecialOp
  * [ ] CAstArrayDesignator
  * [ ] CAstStringConstant.

# 체크리스트

* [ ] CAstConstant
* [ ] CAstStringConstant
* [ ] CAstDesignator
* [ ] CAstArrayDesignator
* [x] CAstFunctionCall
* [x] CAstBinaryOp
* [ ] CAstSpecialOp
* [x] CAstUnaryOp
* [x] CAstModule
* [x] CAstProcedure
* [x] CAstStatAssign
* [x] CAstStatCall
* [x] CAstStatIf
* [x] CAstStatReturn
* [x] CAstStatWhile
* [ ] CAstType

