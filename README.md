# MovieRecommender

Модель оценивает вероятность личной оценки от четырёх звёзд по описанию фильма и рейтингу TMDB.

## Запуск в PowerShell

```
uv venv --python 3.11
uv pip install -r requirements.txt
.\.venv\Scripts\python.exe src/main.py
```

Для старого эксперимента добавьте флаг `--knn`. При первом запуске потребуется загрузка paraphrase-multilingual-MiniLM-L12-v2.

## Локальные данные

Положите rated_movies.csv, ml-latest-small.zip и movielens_metadata.csv.gz в data. Для исключения просмотренных фильмов добавьте data/letterboxd-*/watched.csv. Скрипт src/formation_matrix_feature/parserAPIdataset.py принимает путь к рейтингу через --ratings и использует TMDB_API_KEY.

Результаты сохраняются в data/recommendations.csv и data/top20.csv. Папка data исключена из Git.

## Расширенный каталог

Скачайте [movies_metadata.csv](https://www.kaggle.com/api/v1/datasets/download/rounakbanik/the-movies-dataset/movies_metadata.csv) и сохраните полученный ZIP как `data/movies_metadata.zip`. Запустите `.\.venv\Scripts\python.exe src/main.py --full`.

Этот режим добавляет фильмы по TMDB ID и сохраняет отдельные файлы `data/recommendations_full.csv` и `data/top20_full.csv`. В топ допускаются все непросмотренные фильмы с описанием, рейтингом и хотя бы одним голосом TMDB. При малом числе голосов рейтинг может быть ненадёжным.
