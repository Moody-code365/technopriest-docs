# technopriest // docs

База знаний и документация инфраструктуры за [technopriest.net](https://technopriest.net).

Здесь живёт всё что я строю: как оно устроено, почему сделано именно так, и заметки
по ходу обучения. Документация — часть проекта, а не отдельная платформа: это markdown
в git, который автоматически собирается в этот сайт на каждый push.

> *The machine remembers what the mind forgets.*

---

## Разделы

<div class="grid cards" markdown>

-   :material-server-network: **Infrastructure**

    Как устроены сервисы, пайплайны и сети. Архитектура, схемы, решения.

    [:octicons-arrow-right-24: Открыть](infrastructure/index.md)

-   :material-cog-box: **Services**

    Конкретные сервисы и боты: что делают, как развёрнуты, как обслуживать.

    [:octicons-arrow-right-24: Открыть](services/index.md)

-   :material-school: **Learning notes**

    Заметки по концепциям, которые осваиваю под реальные задачи.

    [:octicons-arrow-right-24: Открыть](learning-notes/index.md)

-   :material-clipboard-text-clock: **Runbooks**

    Пошаговые инструкции «что делать когда» — деплой, восстановление, рутина.

    [:octicons-arrow-right-24: Открыть](runbooks/index.md)

</div>

---

## С чего начать

Первый разобранный кусок инфраструктуры — **[как сайт сам подтягивает проекты с
GitHub](infrastructure/projects-pipeline.md)**: Cloudflare Worker, KV-кэш, и почему
браузер не ходит в GitHub напрямую.
