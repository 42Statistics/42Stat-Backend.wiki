# NestJs
NestJs를 사용하면서 필요했던 테크닉들을 기록한 Wiki page 입니다.

### @ResolveField()
- model에 정의할 필요 없이, Resolver에 정의해두면 알아서 호출되고, 스키마에도 생성됩니다.
- 단, 데코레이터에 어떤 타입을 반환하는지 명시해야 합니다.
- 42Stat에선 연관된 데이터들을 불러와주는 용도로 사용했습니다.
- 반환 Type을 Interface를 만들어서 제공하면 추가적인 확장도 가능해보이고, 다른 ObjectType과 같은 타입을 반환하게 만들면 중첩 쿼리도 가능해집니다.
  - 단, 쿼리의 complexity를 설정하는 것 보단, 애초에 순환 참조를 제거한 형태로 만드는게 더 좋을 것으로 판단했습니다. 기술적으로는 순환 참조도 가능합니다.

### Mapped Type
- Pick, Omit, Intersection 같은 동작이 ObjectType이나 InputType에 대해서 모두 동작합니다. 이를 활용하면 코드 양을 많이 줄일 수 있습니다.

### Multiple endpoints
- Nestjs 에선 GraphQL 로 multiple endpoints 를 사용할 수 있게 해주는데, code first 접근으로는 이것이 동작하지 않는다.
- Decorater를 쓰는 NestJs 의 특징으로 인한 문제인데, 이 Decorater들은 typescript 의 기능이라 NestJs 의 모듈 시스템과 자동으로 호환되지 않기 때문이다. 이를 NestJs 개발자가 오래전에 인지하였지만, 아직까지 고쳐지지 않고 문서도 갱신되지 않은 상태이다...
- https://github.com/nestjs/graphql/pull/1432