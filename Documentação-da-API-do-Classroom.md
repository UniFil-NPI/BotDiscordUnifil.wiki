# Documentação do Código - Google Classroom API e Discord Bot

## Estrutura do Código

Este projeto é composto por duas partes principais:

1. **Iniciação da API do Google Classroom**: Esta parte lida com a autenticação e interação com a API do Google Classroom.
2. **Bot do Discord**: Esta parte lida com a criação de um bot do Discord que interage com o usuário e utiliza os dados obtidos da API do Google Classroom.

---

## Iniciação da API do Google Classroom

### Importações

```python
import os.path
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError
```
As bibliotecas importadas são usadas para autenticação e interação com a API do Google Classroom.
```python
SCOPES = [
   "https://www.googleapis.com/auth/classroom.courses", 
   "https://www.googleapis.com/auth/classroom.coursework.students", 
   "https://www.googleapis.com/auth/classroom.announcements"
]
```
Esses escopos definem as permissões necessárias para acessar os cursos, trabalhos dos alunos e anúncios no Google Classroom.

***

### Classe Google Classroom
Esta classe é responsável por autenticar e obter as credenciais necessárias para acessar a API do Google Classroom.
```python
class GoogleClassroomAuthenticator:
    def __init__(self, token_path="token.json"):
        self.token_path = token_path
        self.creds = None

    def authenticate(self):
        if os.path.exists(self.token_path):
            print("O Token foi carregado com sucesso.")
            self.creds = Credentials.from_authorized_user_file(self.token_path, SCOPES)
            if not self.creds or not self.creds.valid:
                if self.creds and self.creds.expired and self.creds.refresh_token:
                    print("O token foi gerado novamente.")
                    self.creds.refresh(Request())
                else:
                    print("Token inválido ou expirado.")
                    return None
        else:
            print("O Token não existe.")
            return None
        return self.creds
```

***

### Classe GoogleClassroomService
Esta classe utiliza as credenciais autenticadas para interagir com a API do Google Classroom.
```python
class GoogleClassroomService:
    def __init__(self, creds):
        self.creds = creds
        self.service = build("classroom", "v1", credentials=self.creds)

    def list_courses(self, page_size=100):
        try:
            results = self.service.courses().list(pageSize=page_size).execute()
            courses = results.get("courses", [])
            active_courses = [course for course in courses if course.get('courseState') == 'ACTIVE']
            return active_courses
        except HttpError as error:
            print(f"An error occurred: {error}")
            return None

    def list_coursework(self, course_id):
        try:
            results = self.service.courses().courseWork().list(courseId=course_id).execute()
            coursework = results.get("courseWork", [])
            return coursework
        except HttpError as error:
            print(f"An error occurred while fetching coursework: {error}")
            return None
```

***

### Classe Course
Esta classe é um modelo para armazenar os dados de uma sala do classroom.
```python
class Course:
    def __init__(self, course_data):
        self.id = course_data.get("id")
        self.name = course_data.get("name")
        self.section = course_data.get("section")
        self.enrollment_code = course_data.get("enrollmentCode")
        self.course_data = course_data

    def __str__(self):
        return f"Course: {self.name}, Section: {self.section}, Enrollment Code: {self.enrollment_code}"
```

***
### Classe GoogleClassroomManager
Esta classe gerencia a autenticação e as operações de serviço da API do Google Classroom.
```python
class GoogleClassroomManager:
    def __init__(self):
        self.authenticator = GoogleClassroomAuthenticator()
        self.creds = self.authenticator.authenticate()
        if not self.creds:
            raise Exception("Autenticação falhou.")
        self.service = GoogleClassroomService(self.creds)

    def get_courses(self):
        courses_data = self.service.list_courses()
        if courses_data:
            courses = [Course(course_data) for course_data in courses_data]
            return courses
        return []

    def get_coursework(self, course_id):
        coursework_data = self.service.list_coursework(course_id)
        if coursework_data:
            return coursework_data
        return []
```

