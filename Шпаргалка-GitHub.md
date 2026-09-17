Команды `gh` и `git` для задач, веток и PR. Команды для доски — на странице [[Доска]].

`gh` лежит в `C:\Program Files\GitHub CLI\gh.exe` и может не быть в PATH:

```bash
GH="/c/Program Files/GitHub CLI/gh.exe"
```

## Задачи

```bash
# задача целиком
"$GH" issue view 187

# задачи фичи
"$GH" api repos/nervan-iwnl/Epoch/issues/195/sub_issues --jq '.[] | "#\(.number) \(.state) \(.title)"'

# все фичи вехи
"$GH" issue list --label фича --milestone "0. Фундамент и вход"

# открытые задачи вехи
"$GH" issue list --milestone "0. Фундамент и вход" --search "-label:фича"
```

## Новая задача

```bash
"$GH" issue create --title "identity: ..." --milestone "0. Фундамент и вход" --label go,вечер

# прицепить задачу CHILD к фиче PARENT
ID=$("$GH" api repos/nervan-iwnl/Epoch/issues/CHILD --jq .id)
"$GH" api repos/nervan-iwnl/Epoch/issues/PARENT/sub_issues -F sub_issue_id="$ID"
```

## Ветка и PR

```bash
git switch main && git pull
git switch -c 187-argon2id
# ... коммиты ...
git push -u origin HEAD
"$GH" pr create --fill --body "Closes #187"

# статус проверок
"$GH" pr checks
```

В main — только через PR: действует ruleset, обязательная проверка `ci-ok`.

## Полезное

| Команда | Что делает |
| --- | --- |
| `"$GH" pr view --web` | открыть PR в браузере |
| `"$GH" pr diff` | дифф PR |
| `git log --oneline --graph -20` | история веток |
