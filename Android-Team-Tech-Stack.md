# Dependency Injection

## 1. 활용 기술
### 1-1. 라이브러리명
* `Dagger-Hilt`

### 1-2. 버전
* `2.51.1`

<br>

## 2. 활용 목적
> 안드로이드 프레임워크 개발 환경에서 안드로이드 주요 컴포넌트를 비롯한 객체들에 의존성을 자동으로 주입하기 위함

<br>

## 3. 기술 선택 이유
### 3-1. 컴파일 타임 주입의 성능 상 이점
* 안정성
  * 컴파일 타임에 의존성 그래프를 구축하고 검증하기 때문에 런타임에서의 오류 가능성 축소

* 속도
  * 컴파일 타임 처리를 통해 런타임에 진행하는 것보다 앱 실행 속도 상 이점 확보 가능

<br>

### 3-2. 사용 방식에서의 이점
> Annotation 사용의 높은 명시성

* 어노테이션 기반으로 의존성 주입 방식을 구성하는 방식의 장점
  * 필요한 곳에 어노테이션만 추가하면 의존성 주입이 자동으로 이뤄짐
  * 정해진 어노테이션만 추가하면 되므로, 개발자가 명확한 기준으로 주입 구조를 정의 가능

* 다른 라이브러리인 Koin 주입 방식 : DSL 기반 함수 선언
  * Koin과 비교하였을 때, 어노테이션 기반이 높은 가독성을 가진다고 판단

<br>

### 3-3. 사용 경험
숙달도가 있는 라이브러리를 활용하여 빠른 구현 추구

<br>

## 4. 적용
### 4-1. Module
#### 4-1-1. Module 구성
* Remote
  * NetworkModule

* Local
  * DatabaseModule
  * DataStoreModule

* Data Source
  * DataSourceModule

* Repository
  * RepositoryModule

<br>

#### 4-1-2. Module 정의 방식
* 모듈을 `object`로 정의하고 내부에 `@Provides` 함수 정의

  → 필요한 의존성 생성 시 외부 라이브러리를 활용해야 하는 경우, 구체적인 구현체를 반환하는 함수 정의
  
```
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides
    @Singleton
    fun provideRecipeDatabase(
        @ApplicationContext context: Context,
    ): RecipeDatabase = RecipeDatabase.getInstance(context)

    @Provides
    @Singleton
    fun provideRecipeStepDao(recipeDatabase: RecipeDatabase): RecipeStepDao = recipeDatabase.recipeStepDao()
}
```
<br>

* 모듈을 `interface`로 정의하고 내부에 `@Binds` 함수 정의

  → 객체에 필요한 의존성이 외부 라이브러리를 활용하지 않는 경우

```
@Module
@InstallIn(SingletonComponent::class)
interface DataSourceModule {
    @Binds
    fun bindAuthorizationRemoteDataSource(
        defaultAuthorizationRemoteDataSource: DefaultAuthorizationRemoteDataSource,
    ): AuthorizationRemoteDataSource

    @Binds
    fun bindSessionLocalDataSource(defaultSessionLocalDataSource: DefaultSessionLocalDataSource): SessionLocalDataSource
}
```

<br>

### 4-2. 생명주기 관리
* 모든 의존성을 애플리케이션 전역의 생명주기 동안 싱글톤으로 사용 중
  * DataSource, Repository, Database, Network 관련 객체들

* 각 컴포넌트의 의존성에 맞게 생명주기를 관리할 필요성 떨어짐
  * 데이터 레이어에 존재하는 객체들만을 타 객체에 주입
  * 해당 객체들은 어느 화면에서나 사용될 수 있음 → 애플리케이션 생명주기 전역에서 사용 가능하도록 결정