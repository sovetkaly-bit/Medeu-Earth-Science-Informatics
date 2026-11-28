# CLAUDE.md — Medeu Earth Science Informatics

Воспроизводимые исследования рельефа, спутниковых данных и туристической инфраструктуры (Казахстан, Швейцария, США). Основной проект — `research/R40_KZ`: статья для Earth Science Informatics о надёжности пороговых решений по уклонам (7,5° / 15° / 25°) с решениями **BELOW / ABOVE / ABSTAIN**. Центральный пример — Медеу, Шымбулак, Кок-Жайлау. Репозиторий публичный. Код под лицензией MIT; данные, рисунки и рукопись под неё не попадают (см. `LICENSE_SCOPE.md`).

## Команды (из `research/R40_KZ`)

```bash
cd research/R40_KZ
pip install -r requirements.txt                 # основные зависимости
pip install -r requirements-earthdata.txt       # только для ICESat-2 / HyP3 / Earthdata
python -m unittest discover -s tests -v         # 20 офлайн-тестов на синтетическом рельефе
python -m src.run --site all                    # полный конвейер (нужна сеть: OSM, Planetary Computer и др.)
#   --site medeu|shymbulak|kok_zhailau|kok_zhailau_osm   --no-fabdem   --no-validation
```

- В CI используется Python 3.11. Тесты — `unittest`, не pytest. Перед коммитом прогоняй их.
- Тяжёлые расчёты запускаются в GitHub Actions вручную (`workflow_dispatch`), не локально. Основной workflow — `r40_kz_all_sources.yml`, остальные `r40_*.yml` — отдельные блоки: картография, ICESat-2, HyP3, context, extra.
- Результаты workflow публикуются force-push'ем в служебные ветки `r40-results`, `r40-icesat2`, `r40-extra` и др. Это вывод CI. Не правь эти ветки руками и не сливай их в `main`.
- Earthdata-токен берётся только из секрета `EARTHDATA_TOKEN`. В workflow есть проверка утечки токена; не удаляй её. Токен нельзя печатать, писать в файлы и коммитить.

## Структура R40_KZ

- `src/boundaries.py` — границы из OSM с сохранением происхождения. Квадраты вместо настоящих границ не подставлять.
- `src/sources.py` — DEM: GLO-30, NASADEM, ALOS, FABDEM; эталоны swissALTI3D и USGS 3DEP.
- `src/terrain.py` — уклоны (Horn, Zevenbergen–Thorne, Evans).
- `src/decision.py`, `src/experiment.py` — эксперимент: risk–coverage, AURC, калибровка, bootstrap, LOSO.
- `src/optical.py`, `src/icesat2*.py`, `src/hyp3_s1.py`, `src/estimate_earthdata.py` — спутниковые блоки.
- `src/legacy_pilot.py` — старый пилот, не используется. Не трогай и не импортируй его.
- `config.json` — участки и параметры. `docs/ICESAT2_METHOD.md` — метод для ICESat-2.

## Научные правила (не нарушать)

- Открытой эталонной DTM для Казахстана нет. Качество для Казахстана **не измеряется**: оно переносится со Швейцарии и США и так и подписывается.
- Согласие двух глобальных DEM не считается независимым подтверждением.
- Данные с ограничительными лицензиями (ALOS AW3D30, FABDEM, KazEOSat) в репозиторий не включаются. KazEOSat запрашивается только вручную (`KAZEOSAT_REQUEST_RU.md`).
- Утверждённую концепцию автора не меняй автоматически. Расхождения (например, положение Кок-Жайлау в OSM) выноси отдельными вариантами (`kok_zhailau_osm`).
- В финальном тексте статьи нет оговорок и «воды»: опирайся на концепцию и расчёты автора, новизну проверяй по источникам.

## Стиль

- README и методические документы на русском, код и комментарии на английском.
- Указывай атрибуцию сторонних данных по `LICENSE_SCOPE.md` (Copernicus, OSM ODbL и т. д.).

## Git

- Работай в ветке `claude/<задача>`, коммить и пушь в неё. Pull request открывай только по просьбе. Не делай force-push в `main`.
