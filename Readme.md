# [Книга][Рашка С.] Строим LLM с нуля [RUS, 2025]

<img src="./img/Build-a-Large-Language-Model-From-Scratch.png" alt="Строим LLM с нуля" height="400px" align="right">

<br/>

[Book] [Sebastian Raschka] Build a Large Language Model (From Scratch) [ENG, 2024]

<br/>

**Оригинальные искодные коды:**  
https://github.com/rasbt/LLMs-from-scratch

---

Описание

Говорят, что физик Ричард Фейнман однажды сказал: «Я не понимаю того, что не могу создать». Основываясь на этом же важном принципе, автор бестселлеров Себастьян Рашка шаг за шагом ведет вас к созданию LLM в стиле GPT, которую вы сможете запустить на своем ноутбуке. Это увлекательная книга, которая охватывает каждый этап процесса: от планирования и кодирования до обучения и тонкой настройки.

«Строим LLM с нуля» — это чрезвычайно занимательное путешествие в основы генеративного ИИ. Не полагаясь на существующие библиотеки LLM, вы реализуете в коде базовую модель, превратите ее в классификатор текста и в конечном счете создадите чат-бот, который сможет следовать вашим инструкциям в диалоге. И вы действительно поймете LLM, потому что создали ее сами!

5 причин прочитать:

* Единственное в своем роде руководство по созданию собственной работающей LLM от автора бестселлеров Себастьяна Рашки.
* Самое понятное и исчерпывающее объяснение языковых моделей на данный момент.
* Не полагаясь на существующие библиотеки LLM, вы реализуете в коде базовую модель, превратите ее в классификатор текста и в конечном счете создадите чат-бот, который сможет следовать вашим инструкциям в диалоге.
* И вы действительно поймете LLM, потому что создали ее сами!
* Созданная вами LLM будет работать на любом современном ноутбуке и при необходимости может использовать графические процессоры.

<br/>

---

:warning: С первого раза не смог разобраться в должной мере.  

:triangular_flag_on_post: Мы тут "вроде как с 0" собираем. А по итогу, - выкачивааем из интернета уже готовое, т.к. сомостоятельно обучить, чтобы что-то хоть как-то работало, требуются вычислительные мощности стоимостью под $750k, да и то в случае успеха обучения модели.

Придется вернуться попозже, как появится желание разобраться поглубже. Но похоже, идея которая и была изначально только подтвердилась, что в лучшем случае можно взять что-то готовое.

Если кто из более сообразительных может поделиться своим опытом изучения материала из кнги, будет интересно.

[![Telegram](https://img.shields.io/badge/Telegram-@matematika__org-26A5E4?logo=telegram&logoColor=white)](https://t.me/matematika_org)



<br/>

## Оглавление:

<ol>
  <li>:white_check_mark: :book: Знакомство с большими языковыми моделями</li>
  <li>:white_check_mark: :book: :hammer_and_wrench:  Работа с текстовыми данными</li>
  <li>:book: ▶️⏸️ Программирование механизмов внимания</li>
  <li>:book: ▶️⏸️ Создание GPT-подобной модели для генерации текста с нуля (Соберем модель GPT-2 в коде)</li>
  <li>:book: ▶️⏸️ Предварительное обучение на неразмеченных данных (Предварительно обучим модель GPT-2)</li>
  <li>:book: ▶️⏸️ Тонкая настройка по классификации (Загрузим предварительно обученные веса из OpenAI)</li>
  <li>:book: ▶️⏸️ Тонкая настройка по инструкциям</li>
</ol>

<br/>

<img src="./img/chapter01-pic01.jpg" alt="Этапы создания большой языковой модели">

<br/>

### Python Environment Setup Video

<br/>

[![Link to the video](https://img.youtube.com/vi/yAcWnfsZhzo/0.jpg)](https://www.youtube.com/watch?v=yAcWnfsZhzo)

<br/>

```shell
// Эта команда устанавливает uv
$ curl -LsSf https://astral.sh/uv/install.sh | sh
```

<br/>

```shell
$ mkdir -p ~/projects/dev/llm
$ cd ~/projects/dev/llm
$ git clone https://github.com/webmakaka/Build-a-Large-Language-Model-From-Scratch
$ cd Build-a-Large-Language-Model-From-Scratch/
```

<br/>

```shell
$ uv venv --python 3.12
$ uv pip install -r requirements.txt
```

<br/>

```shell
// Проверка доступности CUDA
$ uv run python -c "import torch; print('CUDA доступна:', torch.cuda.is_available()); print('Видеокарта:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'не найдена')"
```

```
CUDA доступна: True
Видеокарта: NVIDIA GeForce GTX 1650
```

<br/>

```
# Расширения VS Code для работы с Jupyter Notebook
$ code --install-extension ms-python.python
$ code --install-extension ms-toolsai.jupyter
```

<br/>

```shell
// Так не буду запускать
// $ uv run jupyter lab

// Буду так
$ code .
```

<br/>

```shell
// Инфа по загрузке видео карты
$ nvidia-smi
```

<br/>

```shell
// OpenCode и модель Deepseek v4.1:Flash
$ curl -fsSL https://opencode.ai/v2/install | bash
```


<br/>

## Продолжение:

[[Книга][Рашка С.] Создание модели с возможностью логического рассуждения (с нуля) [ENG, 2026]](https://github.com/webmakaka/Build-a-Reasoning-Model-From-Scratch)
