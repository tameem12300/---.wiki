# Библиотеки, которые нужные для этого проекта:
1. впервые это `telebot`, которая помогает создать бота
2. вторая эта `requests`, которая помогает отправить запрос к сервису **OpenWeatherMap**
# Программа Бота - Телеграма
1. чтобы создать бота в телеграме, впервые мы импортируем библиотеку ```telebot``` и подключить токен бота
```python
import telebot
bot = telebot.Telebot("telegram-bot API")
```
* мы разделили на 2 отделных файла. В одном файле записали класс ```WeatherAPI``` чтобы написать специфическую форму для информации о погоде, которую нужно взять с сервиса **OpenWeatherMap**. В другом файле ```telebot.py``` мы записали программу, которая запускает бота работать. 
2. используем декоратор чтобы определить функцию получить сообщение и отправить обратную связь у бота.
* для создания обработчика сообщений для команд '/start' и '/help' : 
```python 
@bot.message_handler(commands=['start', 'help'])
def send_welcome(message):
    if message.text == "/start":  # если команда '/start'
        bot.send_message(message.chat.id, 
                         "Hello, I am a weather bot. I can provide weather conditions all over the world. "
                         "You can ask me about:\n"
                         "- Weather in a specific city\n"
                         "Examples:\n"
                         "weather: Moscow, Russia\n"
                         "I will be happy to help you :)")  
    elif message.text == "/help":  # если команда '/help'
        bot.send_message(message.chat.id, "You can type /start to begin or /help to see this message again.")
```
* метод обработки всех других сообщений:
```python
@bot.message_handler(func=lambda message: True)
def handle_all_messages(message):
    text = message.text.lower()  # приводим текст сообщения к нижнему регистру
    if text.startswith('weather:'):  # если сообщение начинается с 'weather:'
        city_country = text[len('weather:'):].strip()  # извлекаем название города и страны
        handle_weather_request(message, city_country)  # вызываем функцию для обработки запроса погоды
    else:
        bot.send_message(message.chat.id, "Sorry, I didn't understand that. Please use 'weather:' followed by the city and country.")
```
* чтобы создать клавиатуру с кнопками мы используем функцию `InlineKeyboardMarkup` и `InlineKeyboardButton` модуля `types` библиотеки `telebot` 
```python

            keyboard = types.InlineKeyboardMarkup()  # создаем клавиатуру с кнопками
            key_temp = types.InlineKeyboardButton(text='temperature', callback_data=f'temperature_{message.chat.id}')  # кнопка для температуры
            keyboard.add(key_temp)
```

и чтобы клавиатура возникала в чате, мы должны писать 1 важную строку вне всех функций:
```python
bot.polling(none_stop=True)
```
* теперь нам надо писать метод для обработки данных, когда пользователь нажимает на 1 кнопку информации:
```python
@bot.callback_query_handler(func=lambda call: True)
def callback_inline(call):
    try:
        if call.message:  # если сообщение существует
            chat_id = call.message.chat.id
            if call.data.startswith('temperature'):  # если нажата кнопка температуры
                if chat_id in user_data:
                    weather = user_data[chat_id]  # получаем данные пользователя
                    detailed_info = weather.get_weather_temp()  # получаем подробную информацию о температуре
                    
                    bot.send_message(call.message.chat.id, f"Here is more detailed information about the weather:\n{detailed_info}")  # отправляем сообщение с подробной информацией
                else:
                    bot.send_message(call.message.chat.id, "No weather information found. Please start again by typing /start.") 
```
Это пример для 1 кнопки