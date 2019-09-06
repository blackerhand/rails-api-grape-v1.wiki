
## changelog

创建项目 `rails new grape_api --api -d mysql -T --api`


### v0.1

搭建基本环境, 集成:

- rails-i18n
- rack-cors
- figaro
- grape
- hashie
- sawagger
- rubocop
- kaminari

### v0.2

- 添加 users 注册登录
- 添加 grape-entity
- 修复 0.1 的 bug

### v0.3

- `acts-as-taggable-on`
- `rake acts_as_taggable_on_engine:install:migrations`
- `acts_as_commentable_with_threading`
- `rails generate acts_as_commentable_with_threading_migration`
- 添加 puma 部署相关配置

### v0.4

- 完善 authenticate_required
- 完善 owner_required
- 添加 rolify 进行 user 的角色控制
