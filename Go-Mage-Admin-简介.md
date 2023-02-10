介绍

go-mage-admin 是一个基于Gin + Vue + Element UI的后台管理系统框架，实现了RABC的权限控制模型，；免去了权限、api文档、数据持久层等方面的烦恼，简单方便安装即用，助力大家高效地开发后台管理系统。

特性

    遵循 RESTful API 设计规范

    基于 GIN WEB API 框架，提供了丰富的中间件支持（用户认证、跨域、访问日志、追踪ID等）

    基于Casbin的 RBAC 访问控制模型

    JWT 认证

    支持 Swagger 文档(基于swaggo)

    基于 GORM 的数据库存储，可扩展多种类型数据库

    配置文件简单的模型映射，快速能够得到想要的配置

    TODO: 单元测试

内置

    用户管理：用户是系统操作者，该功能主要完成系统用户配置。
    菜单管理：配置系统菜单，操作权限，按钮权限标识等。
    角色管理：角色菜单权限分配、设置角色按机构进行数据范围权限划分。
    参数管理：对系统动态配置常用参数。
    操作日志：系统正常操作日志记录和查询；系统异常信息日志记录和查询。
    登录日志：系统登录日志记录查询包含登录异常。
    系统接口：根据业务代码自动生成相关的api接口文档。

License

[MIT](https://github.com/iifire/go-mage-admin/blob/master/LICENSE.md)

Copyright (c) 2023 yanggaojiao

qq技术交流群: 8888888