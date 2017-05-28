The project is implemented in Eclipse/STS and there is explicit support for this IDE. Although plain Eclipse can be used it is recommended to use STS which is a customized Eclipse appropriate for Spring development. To import the project in this environment follow these simple steps:

Clone the project:

```
git clone https://github.com/REWE-Digital-Bulgaria/microservice-poc.git
```

Switch to the project directory and execute:

```
gradlew eclipse
```

This will prepare the eclipse project files for all subprojects. All subprojects can be imported as an existing projects now.