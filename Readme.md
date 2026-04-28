
# A Simple Gradle Project with Swagger UI

A demo project with latest version of

- Java
- Springboot
- Gradle
- Swagger

## Installation

- Install latest version of Java v25
- Clone the project in your favorite IDE. 
- Select in IDE File - Import - Existing Project 
- Select src/main/java/com/example/demo/application.java and run it.

Access Swagger UI at URL http://localhost:8080/swagger-ui/index.html#

[Project Swagger UI](http://localhost:8080/swagger-ui/index.html#)


## API Reference

##### Get input Name

```http
  GET /hello
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name` | `string` | **Required**. Your Name |

##### Outputs
hello, Your Name

##### Post input Name

```http
  Post /stream
```

| Parameter | Type     | Description                       |
| :-------- | :------- | :-------------------------------- |
| `name`      | `string` | **Required**. Your Name |

##### Outputs
"hello, Your Name" but uses a Post method

##### addNumbers(num1, num2)

| Parameter | Type     | Description                       |
| :-------- | :------- | :-------------------------------- |
| `Numbers`      | `string` | **Required**. Comma delimited Numbers |

##### Outputs
Sum of the Numbers from the input

Gracefully handles null, empty, Characters

Example 1:
- Input: 1,2,3
- Output: A total of 3 supplied and Sum of the numbers is 6

Example 2:
- Input: 1,a,3,b
- Output: A total of 4 numbers supplied but 2 are not valid numbers and Sum of the numbers is 4

Example 3:
- Input: a,b,c
- Output: No valid number(s) found to sum
