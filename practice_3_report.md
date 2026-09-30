# Отчёт по практической работе №3

## Задание 1. Разрешение merge-конфликта

В ветках `conflict/readme-update-1` и `conflict/readme-update-2` были созданы
разные версии `README.md`. При слиянии Git обнаружил конфликт. Итоговый документ
был составлен из полезных частей обоих вариантов, конфликтные маркеры удалены,
а слияние завершено отдельным merge-коммитом.

Контрольная точка итогового merge: `evidence-task1-resolved`.

## Задание 2. Merge и rebase

При merge история содержит отдельный merge-коммит и сохраняет параллельные линии
разработки. Контрольная точка: `evidence-task2-merge`.

После rebase и fast-forward история становится линейной, без дополнительного
merge-коммита. Контрольная точка: `evidence-task2-rebase`.

## Задание 3. Interactive rebase

В ветке `feature/calculator` сначала были созданы шесть учебных коммитов. Через
`git rebase -i HEAD~6` два WIP/fix-коммита были объединены через `fixup`, пустой
коммит удалён через `drop`, а полезные коммиты получили понятные сообщения.

Контрольные точки:

- грязная история: `evidence-task3-dirty`;
- чистая история: `evidence-task3-clean`.

Итоговая история состоит из трёх коммитов:

1. `feat: implement add function`;
2. `feat: implement subtract function`;
3. `docs: add calculator README`.

## Задание 4. Multi-remote

Основной репозиторий размещён на GitHub. Второй remote `mirror` используется для
резервной копии проекта. Тестовый коммит должен быть отправлен в оба удалённых
репозитория.

## Задание 5. Cherry-pick, reflog и revert

Через `cherry-pick` в `main` перенесён только коммит
`fix: critical bug in calculator`; экспериментальные функции остались в ветке
`hotfix/urgent-fix`.

После удаления временной ветки коммит с `important_data.md` был найден через
`git reflog`, восстановлен и проверен. Контрольная точка:
`evidence-task5-recovered`.

Коммит с `BROKEN_CODE` отменён через `git revert`. История не переписана: в ней
остались исходный вредный коммит и отдельный revert-коммит.

## Команды для скриншотов

```bash
# Задание 1: финальный README
git show evidence-task1-resolved:README.md

# Задание 2: merge и rebase
git log --oneline --graph evidence-task2-merge -5
git log --oneline --graph evidence-task2-rebase -5

# Задание 3: до и после interactive rebase
git log --oneline evidence-task3-dirty -6
git log --oneline evidence-task3-clean -3
cat calculator.py

# Задание 4: два remote
git remote -v

# Задание 5: cherry-pick, reflog и revert
git log --oneline evidence-task5-cherry-pick -3
cat calculator.py
git reflog
git show evidence-task5-recovered:important_data.md
git log --oneline evidence-task5-revert -3
```
