# ORM_FINAL

## Запуск:
```
docker-compose up -d
```

Swagger UI доступен по адресу:
`http://localhost:8080/swagger-ui/index.html`

## REST
### course-controller
- `GET /api/courses/{id}`
- `GET /api/courses`
- `GET /api/courses/{courseId}/modules`
- `GET /api/courses/{id}/with-modules`
- `GET /api/courses/teacher/{teacherId}`
- `GET /api/courses/teacher/{teacherId}`
- `PUT /api/courses/{id}`
- `DELETE /api/courses/{id} `
- `POST /api/courses`
- `POST /api/courses/{courseId}/tags/{tagId}`
- `POST /api/courses/{courseId}/modules`
### assignment-controller
- `GET /api/assignments/{id}`
- `GET /api/assignments/{assignmentId}/submissions`
- `GET /api/assignments/submissions/student/{studentId}`
- `GET /api/assignments/lesson/{lessonId}`
- `GET /api/assignments/course/{courseId}`
- `POST /api/assignments`
- `POST /api/assignments/{assignmentId}/submit`
- `PUT /api/assignments/submissions/{submissionId}/grade`
### quiz-controller
- `GET /api/quizzes/{quizId}/submissions`
- `GET /api/quizzes/submissions/student/{studentId}`
- `GET /api/quizzes/module/{courseModuleId}`
- `POST /api/quizzes`
- `POST /api/quizzes/{quizId}/take`
- `POST /api/quizzes/{quizId}/questions`
- `POST /api/quizzes/questions/{questionId}/options`
### enrollment-controller
- `GET /api/enrollments/student/{studentId}`
- `GET /api/enrollments/student/{studentId}/courses`
- `GET /api/enrollments/course/{courseId}`
- `GET /api/enrollments/check`
- `DELETE /api/enrollments`
- `POST /api/enrollments`

## Стек
- Spring Boot 3, Spring Data JPA, Hibernate, PostgreSQL

## Аутентификация и роли
- Добавил Spring Security, но не реализовывал авторизацию и доступ к эндпоинтам по ролям. Чтобы тестировать систему необходимо получить пароль из логов запуска приложения (Using generated security password: ***)
- Тестировал систему через JUNit и Postman

