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

```python
@bot.event
async def on_ready():
    await bot.tree.sync()  
    send_daily_message.start()

    loaded_commands = len(bot.tree.get_commands())

    print(f'{loaded_commands} comandos carregados.')


```

Este evento é disparado quando o bot está pronto e sincronizado com o Discord. Ele também inicia uma tarefa que envia mensagens diárias em um horário específico. Sua função é mais de debugging.

### Comando `/materias`

```python
@bot.tree.command(name="materias")
async def courses_command(interaction: discord.Interaction):
    await interaction.response.defer(ephemeral=True)
    try:
        manager = GoogleClassroomManager()
        courses = manager.get_courses()

        if courses is None or not courses:
            await interaction.followup.send("Erro ao acessar a API do Google", ephemeral=True)
            return

        paginator = Paginator(items=courses, per_page=5, title="Matérias Disponíveis", formatter=format_course)
        embed = paginator.generate_embed()
        await interaction.followup.send(embed=embed, view=paginator, ephemeral=True)
    except Exception as e:
        await interaction.followup.send(f"Ocorreu um erro: {e}", ephemeral=True)
```
Este comando permite que os usuários listem as matérias disponíveis no Google Classroom. O bot responde com uma lista paginada de cursos.

### Comando `/tarefas`

```python
@bot.tree.command(name="tarefas")
async def coursework_command(interaction: discord.Interaction, course_id: str):
    await interaction.response.defer(ephemeral=True)
    try:
        manager = GoogleClassroomManager()
        courses = manager.get_courses()
        course = next((course for course in courses if course.id == course_id), None)

        if course is None:
            await interaction.followup.send("Curso não encontrado.", ephemeral=True)
            return

        coursework = manager.get_coursework(course_id)

        if coursework is None or not coursework:
            await interaction.followup.send("Ocorreu um erro ao acessar a API.", ephemeral=True)
            return

        valid_coursework = []
        now = datetime.datetime.now(pytz.timezone("America/Sao_Paulo"))

        for work in coursework:
            due_date = work.get("dueDate")
            due_time = work.get("dueTime")
            if due_date and due_time:
                due_datetime = get_due_datetime(due_date, due_time)
                if due_datetime > now:
                    work["due_date"] = due_datetime
                    valid_coursework.append((course.name, work))

        valid_coursework.sort(key=lambda x: x[1].get("due_date"))

        paginator = Paginator(items=valid_coursework, title=f"Atividades de {course.name}", formatter=lambda work: format_coursework(work))
        embed = paginator.generate_embed()
        await interaction.followup.send(embed=embed, view=paginator, ephemeral=True)
    except Exception as e:
        await interaction.followup.send(f"Ocorreu um erro: {e}", ephemeral=True)
```

Permite que os usuários vejam as tarefas de uma matéria específica. As tarefas são filtradas para exibir apenas aquelas que ainda não venceram.

### Comando `/calendario`

```python
@bot.tree.command(name="calendario")
async def calendar_command(interaction: discord.Interaction):
    await interaction.response.defer(ephemeral=True)
    try:
        manager = GoogleClassroomManager()
        courses = manager.get_courses()

        if courses is None or not courses:
            await interaction.followup.send("Nenhum curso encontrado ou ocorreu um erro ao acessar a API.", ephemeral=True)
            return

        all_coursework = []
        now = datetime.datetime.now(pytz.timezone("America/Sao_Paulo"))

        for course in courses:
            coursework = manager.get_coursework(course.id)
            if coursework:
                for work in coursework:
                    due_date = work.get("dueDate")
                    due_time = work.get("dueTime")
                    if due_date and due_time:
                        due_datetime = get_due_datetime(due_date, due_time)
                        if due_datetime > now:
                            work["due_date"] = due_datetime
                            all_coursework.append((course.name, work))

        all_coursework.sort(key=lambda x: x[1].get("due_date"))

        paginator = Paginator(items=all_coursework, per_page=10, title="Calendário de Atividades", formatter=format_coursework)
        embed = paginator.generate_embed()
        await interaction.followup.send(embed=embed, view=paginator, ephemeral=True)
    except Exception as e:
        await interaction.followup.send(f"Ocorreu um erro: {e}", ephemeral=True)
```
Este comando lista todas as tarefas futuras de todas as matérias, ordenadas pela data de entrega, permitindo ao usuário visualizar seu calendário de atividades.

### Comando `/notificar`

```python
@bot.tree.command(name="notificar")
async def notify_command(interaction: discord.Interaction):
    user_id = interaction.user.id
    current_preference = get_notification_preference(user_id)
    
    new_preference = not current_preference
    set_notification_preference(user_id, new_preference)
    
    if new_preference:
        await interaction.response.send_message("A notificação foi ativada", ephemeral=True)
    else:
        await interaction.response.send_message("A notificação foi desativada", ephemeral=True)
```

Este comando alterna as preferências de notificação do usuário. Quando ativado, o bot enviará notificações automáticas sobre tarefas pendentes.

---

## Tarefas Repetidas

### Envio de Mensagens Diárias

O bot possui uma tarefa que envia uma mensagem diariamente em um horário específico. Esta tarefa é útil para lembrar os usuários de verificar suas tarefas e pendências.

---

## Função `main`

```python

def main():
    bot.run(TOKEN)

if __name__ == '__main__':
    main()

```
A função `main` é o ponto de entrada do script, responsável por iniciar o bot e manter sua operação contínua.



---
