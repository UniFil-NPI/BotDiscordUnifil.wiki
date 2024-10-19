# Documentação do Código - Redis Cache

## Estrutura do Código

Este documento descreve a implementação de um cache usando Redis como banco de dados NoSQL para armazenar dados temporários, como informações de cursos, estudantes e atividades. O cache é utilizado para reduzir chamadas desnecessárias à API e melhorar a performance do sistema.

---

## Importações

import redis  
import json  
from datetime import date

### Módulos Externos

- `redis`: Biblioteca que fornece uma interface Python para interagir com o Redis, um banco de dados NoSQL em memória.
- `json`: Utilizada para serializar e desserializar objetos Python em formato JSON.
- `date`: Módulo da biblioteca `datetime`, usado para manipulação de datas.

---

## Classe RedisCache

A classe `RedisCache` encapsula as operações relacionadas ao armazenamento, recuperação e manipulação de dados no Redis. A seguir, detalharemos cada método.

### Inicialização

```python
class RedisCache:  
    def __init__(self, host='localhost', port=6379, db=0):  
        self.client = redis.StrictRedis(host=host, port=port, db=db, decode_responses=True)
```

Este método inicializa a conexão com o banco de dados Redis, utilizando as configurações padrão de `host`, `port` e `db`. A variável `decode_responses=True` garante que os dados recebidos e enviados sejam strings.

---

### Métodos

#### set_cache

```python
def set_cache(self, key, value, expiration=1800):  
    try:  
        value_json = json.dumps(value, default=self.json_serializer)  
        self.client.set(key, value_json, ex=expiration)  
        print(f"Valor armazenado no cache com a chave: {key}")  
    except Exception as e:  
        print(f"Erro ao armazenar no cache: {e}")
```
Este método armazena um valor no cache Redis. Ele recebe uma chave `key`, o valor a ser armazenado `value`, e um tempo de expiração opcional (padrão de 30 minutos). O valor é serializado em JSON para armazenamento.

#### get_cache

```python
def get_cache(self, key):  
    try:  
        value_json = self.client.get(key)  
        if value_json:  
            return json.loads(value_json)  
        else:  
            print(f"Chave {key} não encontrada no cache.")  
            return None  
    except Exception as e:  
        print(f"Erro ao recuperar do cache: {e}")  
        return None
```
Recupera um valor armazenado no cache com base em sua chave `key`. Se a chave não for encontrada, retorna `None`.

#### json_serializer

```python
def json_serializer(self, obj):  
    """ Função auxiliar para serializar tipos complexos """  
    if isinstance(obj, date):  
        return obj.isoformat()  
    raise TypeError(f"Object of type {type(obj)} is not JSON serializable")
```
Este método é utilizado para serializar tipos complexos como objetos `date` para o formato ISO antes de armazená-los no Redis.

#### clear_cache

```python
def clear_cache(self, key):  
    try:  
        self.client.delete(key)  
        print(f"Chave {key} removida do cache.")  
    except Exception as e:  
        print(f"Erro ao remover do cache: {e}")
```

Remove um item do cache com base na chave `key`.

#### clear_all_cache

```python
def clear_all_cache(self):  
    try:  
        self.client.flushdb()  
        print("Todos os dados do cache foram removidos.")  
    except Exception as e:  
        print(f"Erro ao limpar o cache: {e}")
```
Este método remove todos os dados armazenados no cache.

#### get_cached_students

```python
def get_cached_students(self, course_id):  
    cache_key = f"course_{course_id}_students"  
    return self.get_cache(cache_key)
```

Recupera a lista de estudantes de um curso específico, armazenada no cache com a chave `course_{course_id}_students`.

#### set_cached_students

```python
def set_cached_students(self, course_id, students_data, expiration=3600):  
    cache_key = f"course_{course_id}_students"  
    self.set_cache(cache_key, students_data, expiration)  
    print(f"Students for course {course_id} cached.")
```
Armazena a lista de estudantes de um curso no cache.

#### get_cached_courses

```python
def get_cached_courses(self):  
    cache_key = "active_courses"  
    return self.get_cache(cache_key)
```

Recupera a lista de cursos ativos armazenada no cache.

#### set_cached_courses

```python
def set_cached_courses(self, courses_data, expiration=3600):  
    cache_key = "active_courses"  
    self.set_cache(cache_key, courses_data, expiration)
```
Armazena a lista de cursos ativos no cache.

#### get_cached_coursework

```python
def get_cached_coursework(self, course_id):  
    cache_key = f"course_{course_id}_coursework"  
    return self.get_cache(cache_key)
```
Recupera as atividades de um curso específico, armazenadas no cache com a chave `course_{course_id}_coursework`.

#### set_cached_coursework

```python
def set_cached_coursework(self, course_id, coursework_data, expiration=3600):  
    cache_key = f"course_{course_id}_coursework"  
    self.set_cache(cache_key, coursework_data, expiration)
```

Armazena as atividades de um curso específico no cache.

#### get_cached_pendings

```python
def get_cached_pendings(self, course_id):  
    cache_key = f"course_{course_id}_pendings"  
    return self.get_cache(cache_key)
```
Recupera as atividades pendentes de um curso específico, armazenadas no cache com a chave `course_{course_id}_pendings`.

#### set_cached_pendings

```python
def set_cached_pendings(self, course_id, pendings_data, expiration=3600):  
    cache_key = f"course_{course_id}_pendings"  
    self.set_cache(cache_key, pendings_data, expiration)
```
Armazena as atividades pendentes de um curso específico no cache.

---
