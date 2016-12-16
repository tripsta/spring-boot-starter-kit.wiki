 > Using STS

- New project -> Spring Starter 
  - uname: `foo`
  - artifact: `foo`
  - group: `com.sbsk.foo`
  - package: `com.sbsk.foo`
  - path: `application/foo`
- In the new folder (`application/foo`):
  - Delete `gradle` folder
  - Delete `gradlew` and `gradlew.bat` files
  - Delete `WebApplication.java` and test files (`WebApplicationTest.java`?)
- In the `application/foo/build.gradle`:
  - Remove existing dependencies and add the required from you
- In the root's `application/settings.gradle`:
  - add `include 'foo'`
- In the sub-projects' `build.gradle` dependencies:
  - Add `compile project(':dto')` if the project is used in this sub-project
- REfresh IDE's gradle project