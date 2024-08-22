# Documentação do Código - Bot do Discord para Google Classroom

## Estrutura do Código

Esta página abordará a estrutura e dissertação do código do bot em sí, seus comandos, lógicas internas e organização de cada um dos componentes relacionados as funções fora da API do classroom.

---

## Importações

```python
from typing import List, Tuple, Any, Final
import discord
from discord.ext import commands, tasks
from discord import Embed
import json     
import os
from dotenv import load_dotenv
from classroom_api import GoogleClassroomManager
import datetime
import pytz
```

### Módulos Externos

Os módulos externos incluem bibliotecas do Discord, manipulação de datas e horários, gerenciamento de variáveis de ambiente e manipulação de arquivos JSON. Estes são essenciais para a operação do bot e sua integração com a API do Google Classroom.

### Módulos Internos

O módulo `classroom_api` é responsável por interagir diretamente com a API do Google Classroom, fornecendo métodos para listar cursos e tarefas, além de gerenciar a autenticação. Ele é listado na outra página da wiki, lá - você poderá encontrar todas as funções e funcionalidades de uma forma elaborada.

---

## Configuração Inicial

### Carregamento das Variáveis de Ambiente

```python
load_dotenv()
```

O código carrega variáveis de ambiente de um arquivo `.env` para configurar o bot, especialmente o token de autenticação do Discord. O token é uma variável sensível, que não será armazenada aqui no repo.

### Configuração de Intents do Discord

```python
intents = discord.Intents.default()
intents.message_content = True
```

As intents são configuradas para permitir que o bot leia o conteúdo das mensagens. Elas são usadas mais em específico em cada um dos comandos que precisam de um input.

### Inicialização do Bot

O bot é inicializado usando o token fornecido pela variável de ambiente e configurado para responder a comandos específicos, definidos mais adiante.

```python
bot = commands.Bot(command_prefix="!", intents=intents)
```
---

## Gerenciamento de Notificações

### Funções de Manipulação de Preferências

```python

def load_notification_preferences():
    if os.path.exists(NOTIFICATION_FILE):
        with open(NOTIFICATION_FILE, 'r') as f:
            return json.load(f)
    return {}

def save_notification_preferences(preferences):
    with open(NOTIFICATION_FILE, 'w') as f:
        json.dump(preferences, f)

def set_notification_preference(user_id, enabled):
    preferences = load_notification_preferences()
    preferences[str(user_id)] = enabled
    save_notification_preferences(preferences)

def get_notification_preference(user_id):
    preferences = load_notification_preferences()
    return preferences.get(str(user_id), False)
```

O código inclui funções para carregar, salvar e modificar as preferências de notificação dos usuários. Estas funções leem e escrevem em um arquivo JSON que armazena as preferências de cada usuário. Atualmente existe uma única preferência, a de armazenar a notificação do usuário caso ele deseje ser notificado para receber avisos de pendÊncias.

### Definição de Data e Hora de Entrega

```python
def get_due_datetime(due_date, due_time):
    timezone_utc = pytz.utc
    timezone_local = pytz.timezone("America/Sao_Paulo")

    naive_datetime = datetime.datetime(
        year=due_date["year"],
        month=due_date["month"],
        day=due_date["day"],
        hour=due_time.get("hours", 0),
        minute=due_time.get("minutes", 0)
    )

    utc_datetime = timezone_utc.localize(naive_datetime)

    localized_datetime = utc_datetime.astimezone(timezone_local)

    return localized_datetime
```
Uma função específica é responsável por calcular e ajustar a data e a hora de entrega de tarefas, levando em consideração os fusos horários (UTC e o horário de São Paulo).

---

## Classe Paginator

```python
class Paginator(discord.ui.View):
    def __init__(self, items: List[Any], per_page: int = 1, title: str = "Paginator", formatter: Any = None):
        super().__init__(timeout=None)
        self.items = items
        self.per_page = per_page
        self.page = 0
        self.title = title
        self.formatter = formatter
        self.update_buttons()

    @property
    def max_page(self):
        return (len(self.items) - 1) // self.per_page

    def generate_embed(self):
        embed = discord.Embed(title=self.title, color=0x00ff00)
        start = self.page * self.per_page
        end = start + self.per_page
        for item in self.items[start:end]:
            formatted_item = self.formatter(item)
            embed.add_field(name=formatted_item["title"], value=formatted_item["description"], inline=False)
        embed.set_footer(text=f"Página {self.page + 1} de {self.max_page + 1}")
        return embed

    def update_buttons(self):
        self.children[0].disabled = self.page == 0
        self.children[1].disabled = self.page >= self.max_page

    @discord.ui.button(label="<", style=discord.ButtonStyle.secondary, custom_id='left')
    async def previous_page(self, interaction: discord.Interaction, button: discord.ui.Button):
        if self.page > 0:
            self.page -= 1
        self.update_buttons()
        await interaction.response.edit_message(embed=self.generate_embed(), view=self)

    @discord.ui.button(label=">", style=discord.ButtonStyle.secondary, custom_id='right')
    async def next_page(self, interaction: discord.Interaction, button: discord.ui.Button):
        if self.page < self.max_page:
            self.page += 1
        self.update_buttons()
        await interaction.response.edit_message(embed=self.generate_embed(), view=self)
```
Esta classe lida com a paginação de listas longas de itens, como cursos e tarefas, para apresentação no Discord. Ela gera embeds paginados, que são mensagens no Discord formatadas de maneira iunterativa para o usuário, permitindo navegação entre as páginas usando botões.

---

## Formatação de Dados

### Formatação de Cursos e Tarefas

```python
def format_course(course: Any) -> dict:
    return {
        "title": f"{course.name} (ID: {course.id})",
        "description": f'Descrição: {course.course_data.get("descriptionHeading", "Sem descrição")}\nCódigo: {course.course_data.get("enrollmentCode", "Nenhum Código")}'
    }

def format_coursework(coursework: Tuple[str, Any]) -> dict:
    course_name, work = coursework
    due_date = work.get("due_date")
    if due_date:
        due_display = due_date.strftime("%A, %d %B %Y, %H:%M")
    else:
        due_display = "Sem data de entrega"
    return {
        "title": f"{course_name} - {work['title']}",
        "description": f"Data de entrega: {due_display}"
    }
```
Duas funções são utilizadas para formatar as informações de cursos e tarefas para exibição no Discord, garantindo que os dados sejam apresentados de forma clara e organizada.

---

## Eventos e Comandos do Bot

### Evento `on_ready`

```
Este evento é disparado quando o bot está pronto e sincronizado com o Discord. Ele também inicia uma tarefa que envia mensagens diárias em um horário específico. Sua função é mais de debugging.

### Comando `/materias`

Este comando permite que os usuários listem as matérias disponíveis no Google Classroom. O bot responde com uma lista paginada de cursos.

### Comando `/tarefas`

Permite que os usuários vejam as tarefas de uma matéria específica. As tarefas são filtradas para exibir apenas aquelas que ainda não venceram.

### Comando `/calendario`

Este comando lista todas as tarefas futuras de todas as matérias, ordenadas pela data de entrega, permitindo ao usuário visualizar seu calendário de atividades.

### Comando `/notificar`

Este comando alterna as preferências de notificação do usuário. Quando ativado, o bot enviará notificações automáticas sobre tarefas pendentes.

---

## Tarefas Repetitivas

### Envio de Mensagens Diárias

O bot possui uma tarefa que envia uma mensagem diariamente em um horário específico. Esta tarefa é útil para lembrar os usuários de verificar suas tarefas e pendências.

---

## Função `main`

A função `main` é o ponto de entrada do script, responsável por iniciar o bot e manter sua operação contínua.

---
