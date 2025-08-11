# Настройка разрешений для агента GitHub для создания веток

## Способы предоставления доступа

### 1. Использование Personal Access Token (PAT)

#### Шаг 1: Создание токена
1. Перейдите в **Settings** вашего профиля GitHub
2. Выберите **Developer settings** → **Personal access tokens** → **Tokens (classic)**
3. Нажмите **Generate new token (classic)**
4. Выберите необходимые права:
   - `repo` - полный доступ к приватным репозиториям
   - `public_repo` - доступ только к публичным репозиториям
   - `workflow` - если нужно обновлять GitHub Actions workflows

#### Шаг 2: Добавление токена в секреты репозитория
1. Откройте ваш репозиторий на GitHub
2. Перейдите в **Settings** → **Secrets and variables** → **Actions**
3. Нажмите **New repository secret**
4. Имя: `GH_TOKEN` или `BOT_TOKEN`
5. Значение: вставьте созданный токен

### 2. Использование GitHub App

#### Преимущества GitHub App:
- Более детальные разрешения
- Автоматическая ротация токенов
- Лучший контроль доступа

#### Создание GitHub App:
1. **Settings** → **Developer settings** → **GitHub Apps**
2. **New GitHub App**
3. Настройте разрешения:
   - **Repository permissions**:
     - Contents: Read & Write
     - Pull requests: Write (если нужно)
     - Actions: Write (если нужно)
4. Установите приложение в репозиторий

### 3. Использование GITHUB_TOKEN (встроенный)

Для простых операций можно использовать встроенный `GITHUB_TOKEN`:

```yaml
# .github/workflows/create-branch.yml
name: Create Branch
on:
  workflow_dispatch:
    inputs:
      branch_name:
        description: 'Name of the branch to create'
        required: true

jobs:
  create-branch:
    runs-on: ubuntu-latest
    permissions:
      contents: write  # Важно! Разрешение на запись
    steps:
      - uses: actions/checkout@v4
        
      - name: Create new branch
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git checkout -b ${{ github.event.inputs.branch_name }}
          git push origin ${{ github.event.inputs.branch_name }}
```

## Примеры конфигурации GitHub Actions

### Пример 1: Создание ветки с использованием PAT

```yaml
# .github/workflows/create-branch-pat.yml
name: Create Branch with PAT
on:
  workflow_dispatch:
    inputs:
      branch_name:
        description: 'Branch name'
        required: true

jobs:
  create-branch:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.BOT_TOKEN }}  # Используем PAT вместо GITHUB_TOKEN
          
      - name: Configure Git
        run: |
          git config user.name "My Bot"
          git config user.email "bot@example.com"
          
      - name: Create and push branch
        run: |
          git checkout -b ${{ github.event.inputs.branch_name }}
          echo "# New branch" > README_${{ github.event.inputs.branch_name }}.md
          git add .
          git commit -m "Initial commit for ${{ github.event.inputs.branch_name }}"
          git push origin ${{ github.event.inputs.branch_name }}
```

### Пример 2: Автоматическое создание feature веток

```yaml
# .github/workflows/auto-feature-branch.yml
name: Auto Create Feature Branch
on:
  issues:
    types: [opened, labeled]

jobs:
  create-feature-branch:
    if: contains(github.event.label.name, 'feature')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      issues: write
    steps:
      - uses: actions/checkout@v4
        
      - name: Create feature branch
        run: |
          BRANCH_NAME="feature/issue-${{ github.event.issue.number }}"
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git checkout -b $BRANCH_NAME
          git push origin $BRANCH_NAME
          
      - name: Comment on issue
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `✅ Feature branch \`feature/issue-${{ github.event.issue.number }}\` has been created!`
            })
```

### Пример 3: Использование GitHub CLI

```yaml
# .github/workflows/gh-cli-branch.yml
name: Create Branch with GitHub CLI
on:
  workflow_dispatch:
    inputs:
      branch_name:
        description: 'Branch name'
        required: true

jobs:
  create-branch:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        
      - name: Create branch using GitHub CLI
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # Получаем SHA последнего коммита
          SHA=$(git rev-parse HEAD)
          
          # Создаем ветку через API
          gh api \
            --method POST \
            -H "Accept: application/vnd.github+json" \
            /repos/${{ github.repository }}/git/refs \
            -f ref="refs/heads/${{ github.event.inputs.branch_name }}" \
            -f sha="$SHA"
```

## Настройка Branch Protection Rules

Если у вас есть защищенные ветки, нужно настроить исключения:

1. **Settings** → **Branches**
2. Выберите правило защиты или создайте новое
3. В разделе **Restrict who can push to matching branches**:
   - Добавьте пользователя бота
   - Или добавьте GitHub App
   - Или используйте опцию "Allow specified actors to bypass"

### Пример настройки для GitHub App:
```yaml
# Разрешить GitHub App создавать ветки
- Allow force pushes: ✓ (если нужно)
- Allow deletions: ✓ (если нужно)
- Restrict who can push: 
  - Users: github-actions[bot]
  - Apps: your-github-app
```

## Использование в других CI/CD системах

### Jenkins
```groovy
pipeline {
    agent any
    environment {
        GH_TOKEN = credentials('github-token')
    }
    stages {
        stage('Create Branch') {
            steps {
                sh '''
                    git config user.name "Jenkins Bot"
                    git config user.email "jenkins@example.com"
                    git checkout -b feature/new-branch
                    git push https://${GH_TOKEN}@github.com/owner/repo.git feature/new-branch
                '''
            }
        }
    }
}
```

### GitLab CI
```yaml
create-branch:
  script:
    - git config user.name "GitLab Bot"
    - git config user.email "gitlab@example.com"
    - git checkout -b $BRANCH_NAME
    - git push https://oauth2:${GITHUB_TOKEN}@github.com/owner/repo.git $BRANCH_NAME
```

## Безопасность

### Рекомендации:
1. **Используйте минимальные необходимые разрешения**
2. **Ротируйте токены регулярно**
3. **Используйте GitHub Apps вместо PAT когда возможно**
4. **Ограничивайте доступ к определенным репозиториям**
5. **Логируйте все действия агента**

### Пример ограниченных разрешений:
```yaml
# Минимальные разрешения для создания веток
permissions:
  contents: write  # Только это нужно для создания веток
  # Не добавляйте лишние разрешения:
  # actions: write
  # issues: write
  # pull-requests: write
```

## Troubleshooting

### Частые ошибки:

1. **"Permission denied"**
   - Проверьте, что токен имеет права `repo` или `public_repo`
   - Убедитесь, что токен не истек

2. **"Protected branch"**
   - Настройте исключения в Branch Protection Rules
   - Используйте администраторский токен

3. **"Authentication failed"**
   - Проверьте правильность токена в секретах
   - Убедитесь, что используете правильное имя секрета

### Проверка разрешений:
```bash
# Проверить токен
curl -H "Authorization: token YOUR_TOKEN" https://api.github.com/user

# Проверить разрешения репозитория
curl -H "Authorization: token YOUR_TOKEN" https://api.github.com/repos/OWNER/REPO
```

## Дополнительные ресурсы

- [GitHub Actions документация](https://docs.github.com/en/actions)
- [GitHub Apps руководство](https://docs.github.com/en/apps)
- [Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
- [Branch Protection Rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches)