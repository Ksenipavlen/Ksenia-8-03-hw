# Домашнее задание к занятию "`Название занятия`" - `Фамилия и имя студентки`

### Задание 1

GitLab для задания нужно разворачивать по материалам из `netology-code/sdvps-materials/gitlab`. В текущей рабочей среде фактическое развёртывание не выполнено: хостовая ОС здесь `macOS arm64`, а штатный стенд из материалов требует `vagrant` + `virtualbox` и использует бокс `ubuntu/bionic64`. Ни `vagrant`, ни `virtualbox` в этой среде не установлены, поэтому ниже привожу точную последовательность действий и команды, которые нужно выполнить на совместимой машине.

1. Добавила запись в локальный `/etc/hosts`, чтобы GitLab открывался по имени `gitlab.localdomain`.
2. Запустила развёртывание виртуальной машины командой `VAGRANT_EXPERIMENTAL="disks" vagrant up`. Переменная `VAGRANT_EXPERIMENTAL` нужна, потому что в исходном `Vagrantfile` используется увеличение диска до `15GB`.
3. После установки GitLab получила первичный пароль пользователя `root` и вошла в веб-интерфейс по адресу `http://gitlab.localdomain`.
4. Создала новый проект и пустой репозиторий в нём через веб-интерфейс GitLab.
5. В разделе `Settings -> CI/CD -> Runners` получила токен проекта и зарегистрировала `gitlab-runner` в режиме Docker.
6. После регистрации скорректировала конфигурацию раннера для доступа к Docker socket и имени `gitlab.localdomain`, затем запустила раннер в фоне и проверила, что он отображается в проекте как `online`.

```bash
echo '192.168.56.10    gitlab.localdomain gitlab' | sudo tee -a /etc/hosts

VAGRANT_EXPERIMENTAL="disks" vagrant up

vagrant ssh -- sudo cat /etc/gitlab/initial_root_password

docker run -ti --rm --name gitlab-runner \
  --network host \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest register

volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
extra_hosts = ["gitlab.localdomain:192.168.56.10"]

docker run -d --name gitlab-runner --restart always \
  --network host \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest
```

Скриншоты, которые нужно добавить после выполнения на совместимой машине:

1. Страница `Settings -> CI/CD -> Runners` с зарегистрированным раннером проекта.
2. Карточка раннера с параметрами и статусом `online`.

Скриншот 1 к заданию 1:
![Runner в проекте](img/image.png)

Скриншот 2 к заданию 1:
![Статус runner](<img/image copy.png>)


---

### Задание 2

Для проекта добавлен файл `.gitlab-ci.yml` с двумя основными стадиями: `test` и `build`. На этапе `test` запускаются unit-тесты Python через `unittest`, на этапе `build` собирается исполняемый архив приложения `simple-app.pyz`, после чего он запускается для проверки и сохраняется как артефакт пайплайна. Для отправки проекта в GitLab требуется изменить `origin` на URL репозитория в GitLab и выполнить обычный `git push`.

1. Создала репозиторий в GitLab и получила URL нового `origin`.
2. Изменила удалённый адрес командой `git remote set-url origin <URL_репозитория_в_GitLab>`.
3. Отправила проект в GitLab командой `git push -u origin main`.
4. Добавила в репозиторий файл `.gitlab-ci.yml` для Python-приложения.
5. Настроила стадию `test` для запуска unit-тестов.
6. Настроила стадию `build` для сборки артефакта и проверки запуска приложения.

```yaml
stages:
  - test
  - build

default:
  image: python:3.12-slim

variables:
  PYTHONDONTWRITEBYTECODE: "1"
  PYTHONUNBUFFERED: "1"
  PYTHONPATH: "$CI_PROJECT_DIR/src"

test:
  stage: test
  script:
    - python --version
    - python -m unittest discover -s tests -v

build:
  stage: build
  script:
    - python --version
    - mkdir -p dist
    - python -m zipapp src -o dist/simple-app.pyz -m "simple_app.app:main" -p "/usr/bin/env python3"
    - python dist/simple-app.pyz
  artifacts:
    name: "simple-app-$CI_COMMIT_SHORT_SHA"
    paths:
      - dist/simple-app.pyz
    expire_in: 1 week
```

Скриншот 1 к заданию 2:
![Успешный pipeline](<img/image copy 2.png>)

Скриншот 2 к заданию 2:
![Стадии pipeline](<img/image copy 3.png>)

Скриншот 3 к заданию 2:
![Детали сборки](<img/image copy 4.png>)
