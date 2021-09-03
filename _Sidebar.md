## 分层

### 统一格式：A-BB-CCC

- A:错误级别，如1代表模型级错误，2代表服务级错误；
- B:模块名称，哪个区域报错；
- C:具体错误编号，自增即可，一个模块999种错误应该够用；

### Mdole层 

**示例：1-01-001**

模型层错误-用户模型-用户密码错误

### Server层

**示例：201001**

#### 201001 添加任务失败

服务层错误-用户服务-登录错误

### Controller层 Web控制器

**示例：3-01-001**

Web控制器层错误-用户服务-参数错误

### Controller层 API控制器

**示例：401001**

API控制器层错误-用户服务-参数错误

### BaseService 任务服务

**错误码头：201xxx**


| 错误码 | 模块        | 英文描述                                 | 中文描述               |
| ------ | ----------- | ---------------------------------------- | ---------------------- |
| 201001 | BaseService | Delete task failed                       | 删除任务失败           |
| 201002 | BaseService | Deleting the specified audit task failed | 删除指定的审核任务失败 |



### CommonService 通用服务

**错误码头：202xxx**


| 错误码 | 模块          | 英文描述                                   | 中文描述             |
| ------ | ------------- | ------------------------------------------ | -------------------- |
| 202001 | CommonService | Creation failed                            | 创建失败             |
| 202002 | CommonService | Update failed                              | 修改失败             |
| 202003 | CommonService | Delete failed                              | 删除失败             |
| 202004 | CommonService | Associated query failed                    | 关联查询失败         |
| 202005 | CommonService | Add associated data failed                 | 添加关联数据失败     |
| 202006 | CommonService | Failed to modify associated data           | 修改关联数据数据失败 |
| 202007 | CommonService | Modifying individual component data failed | 修改单个组件数据失败 |
| 202008 | CommonService | Failed to delete form data                 | 删除表格数据失败     |


### DiskService 磁盘服务

**错误码头：203xxx**


| 错误码 | 模块        | 英文描述              | 中文描述     |
| ------ | ----------- | --------------------- | ------------ |
| 203001 | DiskService | Add disk failed       | 添加磁盘失败 |
| 203002 | DiskService | Modify disk failed    | 修改磁盘失败 |
| 203003 | DiskService | Failed to delete disk | 删除磁盘失败 |


### ActionService 动作服务

**错误码头：204xxx**


| 错误码 | 模块          | 英文描述                                            | 中文描述                   |
| ------ | ------------- | --------------------------------------------------- | -------------------------- |
| 204001 | ActionService | Delete action failed                                | 删除动作失败               |
| 204002 | ActionService | Add common action failed                            | 添加常用动作失败           |
| 204003 | ActionService | Failed to delete state when deleting common actions | 删除常用动作时删除状态失败 |


### EntityService 实体服务

**错误码头：205xxx**


| 错误码 | 模块         | 英文描述                                             | 中文描述                       |
| ------ | ------------ | ---------------------------------------------------- | ------------------------------ |
| 205001 | EntityServer | Delete entity failed                                 | 删除实体失败                   |
| 205002 | EntityServer | Failed to delete the specified audit entity playlist | 删除指定的审核实体播放列表失败 |

### EventLogService 实体服务

**错误码头：206xxx**


| 错误码                     | 模块 | 英文描述 | 中文描述 |
| -------------------------- | ---- | -------- | -------- |
| ### FollowService 关注服务 |      |          |          |

**错误码头：207xxx**

| 错误码 | 模块 | 英文描述 | 中文描述                                     |
| ------ | ---- | -------- | -------------------------------------------- |
| 207001 |      |          | Concerned about auditing entity task failure |

### LicenseService 许可验证服务层

**错误码头：208xxx**


| 错误码 | 模块           | 英文描述                                                     | 中文描述                     |
| ------ | -------------- | ------------------------------------------------------------ | ---------------------------- |
| 208001 | LicenseService | Invalid authorization                                        | 无效授权                     |
| 208002 | LicenseService | Logout failed except for the administrator's account         | 注销除了管理员的账号失败     |
| 208003 | LicenseService | Invalid license                                              | 无效许可证                   |
| 208004 | LicenseService | The number of activated users is greater than the number of licensed users | 激活用户数量大于许可用户数量 |




### LoginService 登录服务层

**错误码头：209xxx**


| 错误码 | 模块        | 英文描述                             | 中文描述             |
| ------ | ----------- | ------------------------------------ | -------------------- |
| 209001 | LoginServer | Login failed                         | 登录失败             |
| 209002 | LoginServer | Login parameter error                | 登录参数错误         |
| 209003 | LoginServer | User or email address does not exist | 用户或邮箱地址不存在 |
| 209004 | LoginServer | Email format error                   | 邮箱格式错误         |
| 209005 | LoginServer | Illegal Operation                    | 非法登录操作操作     |


### MediaService 媒体服务层

**错误码头：210xxx**


| 错误码 | 模块        | 英文描述                    | 中文描述         |
| ------ | ----------- | --------------------------- | ---------------- |
| 210001 | MediaServer | Add media failed            | 添加媒体失败     |
| 210002 | MediaServer | Modify media failed         | 修改媒体失败     |
| 210003 | MediaServer | Add media service failed    | 添加媒体服务失败 |
| 210004 | MediaServer | Modify media service failed | 修改媒体服务失败 |
| 210005 | MediaServer | Delete media service failed | 删除媒体服务失败 |
| 210006 | MediaServer | Save playlist failed        | 保存播放列表失败 |
| 210007 | MediaServer | Modify playlist failed      | 修改播放列表失败 |
| 210008 | MediaServer | Add timeline failed         | 添加时间线失败   |


### MfaService Mfa服务层

**错误码头：211xxx**


| 错误码 | 模块 | 英文描述 | 中文描述 |
| ------ | ---- | -------- | -------- |
| 211001 | Mfa  | 空白     | 暂时未用 |

### NoteService 动态服务层

**错误码头：212xxx**


| 错误码 | 模块        | 英文描述                     | 中文描述         |
| ------ | ----------- | ---------------------------- | ---------------- |
| 212001 | NoteService | Note dynamic deletion failed | 删除动态失败     |
| 212002 | NoteService | Failed to add Note data      | 添加动态数据失败 |


### OnsetService 动态服务层

**错误码头：213xxx**


| 错误码                            | 模块         | 英文描述                          | 中文描述             |
| --------------------------------- | ------------ | --------------------------------- | -------------------- |
| 213001                            | OnsetService | Failed to delete field data       | 删除现场数据失败     |
| 213002                            | OnsetService | No associated field data          | 不存在关联的现场数据 |
| 213003                            | OnsetService | Add field association data failed | 添加现场关联数据失败 |
| ### OptionsService 系统配置服务层 |              |                                   |                      |

**错误码头：214xxx**


| 错误码 | 模块           | 英文描述                               | 中文描述             |
| ------ | -------------- | -------------------------------------- | -------------------- |
| 214001 | OptionsService | Add update system configuration failed | 添加更新系统配置失败 |


### PermissionService 权限服务层

**错误码头：215xxx**


| 错误码 | 模块              | 英文描述                       | 中文描述         |
| ------ | ----------------- | ------------------------------ | ---------------- |
| 215001 | PermissionService | Add role failed                | 添加角色失败     |
| 215002 | PermissionService | Modify role failed             | 修改角色失败     |
| 215003 | PermissionService | The current role is in use     | 当前角色正在使用 |
| 215004 | PermissionService | Delete role failed             | 删除角色失败     |
| 215005 | PermissionService | Add permission limit failed    | 添加权限限制失败 |
| 215006 | PermissionService | Modify permission limit failed | 修改权限限制失败 |

### DirTemplateService 目录模版 

**错误码头：216xxx**

| 错误码 | 模块               | 英文描述                            | 中文描述         |
| ------ | ------------------ | ----------------------------------- | ---------------- |
| 216001 | DirTemplateServer  | Add subfile failed                  | 添加子文件失败   |
| 216002 | DirTemplateServer  | Add project disk failed             | 添加项目磁盘失败 |
| 216003 | DirTemplateServer  | No Subdirectories Exist             | 不存在子目录     |
| 216004 | DirTemplateService | Failed Modify Parent Directory      | 修改父目录失败   |
| 216005 | DirTemplateService | Project Root Not Exist              | 项目根目录不存在 |
| 216006 | DirTemplateService | Corresponding module does not exist | 对应模块不存在   |
| 216007 | DirTemplateService | Module Not  Allowed                 | 不允许使用模块   |
| 216008 | DirTemplateService | Associated data does not exist      | 关联数据不存在   |
| 216009 | DirTemplateService | The path is not stitched intact     | 路径未拼接完整   |


### ImportExcelService 状态服务

**错误码头：217xxx**

| 错误码 | 模块               | 英文描述                     | 中文描述             |
| ------ | ------------------ | ---------------------------- | -------------------- |
| 217001 | ImportExcelService | Failed to read file          | 读取文件失败         |
| 217002 | ImportExcelService | Excel image overlay          | Excel图像重叠        |
| 217003 | ImportExcelService | Image cells cannot have data | 图片单元格不能有数据 |
| 217004 | ImportExcel        | Excel data cannot be empty   | Excel数据不能为空    |
| 217005 | ImportExcel        | Import data failed           | 导入数据失败         |

### AuthService 权限服务

**错误码头：218xxx**

| 错误码 | 模块        | 英文描述                                            | 中文描述                 |
| ------ | ----------- | --------------------------------------------------- | ------------------------ |
| 218001 | AuthService | Add role permission failed                          | 添加角色权限失败         |
| 218002 | AuthService | Copy project template permission information failed | 拷贝项目模板权限信息失败 |

### MemberService 成员服务

**错误码头：219xxx**

| 错误码 | 模块          | 英文描述             | 中文描述     |
| ------ | ------------- | -------------------- | ------------ |
| 219001 | MemberService | Failed to add member | 添加成员失败 |

### FilterService 过滤条件服务

**错误码头：220xxx**

| 错误码 | 模块          | 英文描述              | 中文描述         |
| ------ | ------------- | --------------------- | ---------------- |
| 220001 | FilterService | Save filter failure   | 保存过滤条件失败 |
| 220002 | FilterService | Delete filter failure | 删除过滤条件失败 |


### ProjectService 项目服务

**错误码头：221xxx**

| 错误码 | 模块           | 英文描述                                      | 中文描述                   |
| ------ | -------------- | --------------------------------------------- | -------------------------- |
| 221001 | ProjectService | Add project failed                            | 添加项目失败               |
| 221002 | ProjectService | Modify project failed                         | 修改项目失败               |
| 221003 | ProjectService | Delete  project failed                        | 删除项目失败               |
| 221004 | ProjectService | Delete project members failed                 | 删除项目成员失败           |
| 221005 | ProjectService | Add disk failed                               | 添加磁盘失败               |
| 221006 | ProjectService | Modify project disk fails when adding project | 添加项目时修改项目磁盘失败 |
| 221007 | ProjectService | Project Disks code exist                      | 项目磁盘编码已存在         |
| 221008 | ProjectService | Delete project disk failed                    | 删除项目磁盘失败           |
| 221009 | ProjectService | Modify project disk failed                    | 修改磁盘失败               |

### FileService 发布服务

**错误码头：222xxx**


| 错误码 | 模块        | 英文描述                      | 中文描述         |
| ------ | ----------- | ----------------------------- | ---------------- |
| 222001 | FileService | Failed to delete file         | 删除文件失败     |
| 222002 | FileService | Add download file failed      | 添加下载文件失败 |
| 222003 | FileService | Delete file submission failed | 删除文件提交失败 |
| 222004 | FileService | Data is referenced            | 数据被引用       |

### SchemaService 模板服务

**错误码头：223xxx**


| 错误码 | 模块          | 英文描述                                               | 中文描述                     |
| ------ | ------------- | ------------------------------------------------------ | ---------------------------- |
| 223001 | SchemaService | Add module failed                                      | 添加模块失败                 |
| 223002 | SchemaService | Modify module failed                                   | 修改模块失败                 |
| 223003 | SchemaService | Delete Module failed                                   | 删除模块失败                 |
| 223004 | SchemaService | Add  horizontal association configuration failed       | 添加水平关联配置失败         |
| 223005 | SchemaService | Add  schema failed                                     | 添加Schema失败               |
| 223006 | SchemaService | Modify Schema failed                                   | 修改Schema失败               |
| 223007 | SchemaService | Delete Schema failed                                   | 删除Schema失败               |
| 223008 | SchemaService | Save association module settings failed                | 保存关联模块设置失败         |
| 223009 | SchemaService | Save  horizontal association configuration failed      | 保存水平关联配置失败         |
| 223010 | SchemaService | Adding association failed                              | 添加关联关系失败             |
| 223011 | SchemaService | Modify label failed                                    | 修改标签失败                 |
| 223012 | SchemaService | Failed to delete label                                 | 删除标签失败                 |
| 223013 | SchemaService | Add page to use data structure configuration failed    | 添加页面使用数据结构配置失败 |
| 223014 | SchemaService | Modify page to use data structure configuration failed | 修改页面使用数据结构配置失败 |
| 223015 | SchemaService | Delete  page using data structure configuration failed | 删除页面使用数据结构配置失败 |


### StatusService 状态服务

**错误码头：224xxx**


| 错误码 | 模块          | 英文描述             | 中文描述     |
| ------ | ------------- | -------------------- | ------------ |
| 224001 | StatusService | Add status failed    | 添加状态失败 |
| 224002 | StatusService | Modify status failed | 修改状态失败 |
| 224003 | StatusService | Delete status failed | 删除状态失败 |


### StepService 工序服务

**错误码头：225xxx**


| 错误码 | 模块        | 英文描述           | 中文描述     |
| ------ | ----------- | ------------------ | ------------ |
| 225001 | StepService | Add step failed    | 添加工序失败 |
| 225002 | StepService | Modify step failed | 修改工序失败 |
| 225003 | StepService | Delete step failed | 删除工序失败 |

### TemplateService 项目模板服务

**错误码头：226xxx**


| 错误码 | 模块            | 英文描述                                     | 中文描述             |
| ------ | --------------- | -------------------------------------------- | -------------------- |
| 226001 | TemplateService | Add project template failed                  | 添加项目模板失败     |
| 226002 | TemplateService | Modify project template failed               | 修改项目模板失败     |
| 226003 | TemplateService | Delete project template failed               | 删除项目模板失败     |
| 226004 | TemplateService | Modify project template configuration failed | 修改项目模板配置失败 |
| 226005 | TemplateService | Reset project template failed                | 重置项目模板失败     |

### TimelogService 时间日志服务

**错误码头：227xxx**


| 错误码 | 模块           | 英文描述                                                  | 中文描述                         |
| ------ | -------------- | --------------------------------------------------------- | -------------------------------- |
| 227001 | TimelogService | Delete time log failure                                   | 删除时间日志失败                 |
| 227002 | TimelogService | Adding an operation fails when adding an event log timer  | 添加事件日志计时器时添加工序失败 |
| 227003 | TimelogService | The current time log has been started by the current user | 当前时间日志已经被当前用户启动   |
| 227004 | TimelogService | 修改时间日志失败                                          | Modify time log failed           |
| 227005 | TimelogService | Delete time log failure                                   | 删除时间日志失败                 |

### ScheduleService 日历服务

**错误码头：228xxx**

| 错误码 | 模块            | 英文描述                      | 中文描述         |
| ------ | --------------- | ----------------------------- | ---------------- |
| 228001 | ScheduleService | Add time log failed           | 添加时间日志失败 |
| 228002 | ScheduleService | Modify time log failed        | 修改时间日志失败 |
| 228003 | ScheduleService | Delete time log failed        | 删除时间日志失败 |
| 228004 | ScheduleService | Add calendar items failed     | 添加日历事项失败 |
| 228005 | ScheduleService | modify calendar items  failed | 修改日历事项失败 |
| 228006 | ScheduleService | Delete calendar items failed  | 删除日历事项失败 |


### UserService 用户服务

**错误码头：229xxx**


| 错误码 | 模块        | 英文描述                                                     | 中文描述                   |
| ------ | ----------- | ------------------------------------------------------------ | -------------------------- |
| 229001 | UserService | Add department failed                                        | 添加部门失败               |
| 229002 | UserService | Modify department failed                                     | 修改部门失败               |
| 229003 | UserService | Delete department failed                                     | 删除部门失败               |
| 229004 | UserService | Add user failed                                              | 添加用户失败               |
| 229005 | UserService | Has exceeded the number of licensed users                    | 已经超过许可用户数量       |
| 229006 | UserService | Update user system configuration failed                      | 更新用户系统配置失败       |
| 229007 | UserService | User exceeds license quantity when modifying account         | 修改账户时用户超过许可数量 |
| 229008 | UserService | Modify account failed                                        | 修改账户失败               |
| 229009 | UserService | Failed to reset user default password                        | 重置用户默认密码失败       |
| 229010 | UserService | Delete account failed                                        | 删除账户失败               |
| 229011 | UserService | Logout user failed                                           | 注销用户失败               |
| 229012 | UserService | Token expired                                                | 令牌过期                   |
| 229013 | UserService | Token error                                                  | 令牌错误                   |
| 229014 | UserService | Two password input mismatch errors                           | 两次密码输入不匹配错误     |
| 229015 | UserService | User old password is wrong                                   | 用户旧密码错误             |
| 229016 | UserService | Password change failed                                       | 修改密码失败               |
| 229017 | UserService | Retrieve passwords up to three passwords per day             | 每天最多找回密码三次密码   |
| 229018 | UserService | After 10 minutes, you can continue to retrieve your password | 10分钟后才能继续找回密码   |
| 229019 | UserService | No current user exists                                       | 不存在当前用户             |
| 229020 | UserService | Update panel settings failed                                 | 更新面板设置失败           |
| 229021 | UserService | Update user personal preferences failed                      | 更新用户个人偏好设置失败   |




### VariableService 自定义服务

**错误码头：230xxx**


| 错误码 | 模块            | 英文描述                                                     | 中文描述                                   |
| ------ | --------------- | ------------------------------------------------------------ | ------------------------------------------ |
| 230001 | VariableService | Add  custom field failed                                     | 添加自定义字段失败                         |
| 230002 | VariableService | Delete custom field failed                                   | 删除自定义字段失败                         |
| 230003 | VariableService | Delete custom field value failed                             | 删除自定义字段值失败                       |
| 230004 | VariableService | Add custom field values failed                               | 添加自定义字段值失败                       |
| 230005 | VariableService | The value of a custom field of a module with a custom field has failed to be deleted | 有自定义字段的模块的自定义字段的值删除失败 |





### ViewService 视图服务

**错误码头：231xxx**


| 错误码 | 模块                   | 英文描述                 | 中文描述         |
| ------ | ---------------------- | ------------------------ | ---------------- |
| 231001 | ViewService            | Switch view failure      | 切换视图失败     |
| 231002 | ViewServiceViewService | Save view failed         | 保存视图失败     |
| 231003 | ViewService            | Save as view failed      | 另存为视图失败   |
| 231004 | ViewService            | Modify view failed       | 修改视图失败     |
| 231005 | ViewService            | Delete view failed       | 删除视图失败     |
| 231006 | ViewService            | Save default view failed | 保存默认视图失败 |





### ExportExcelService 导出Excel服务

**错误码头：233xxx**

| 错误码 | 模块               | 英文描述                                      | 中文描述               |
| ------ | ------------------ | --------------------------------------------- | ---------------------- |
| 233001 | ExportExcelService | Exceeded the maximum number of exported Excel | 超过导出Excel 最大条数 |
| 233002 | ExportExcelService | Excel header cannot be empty                  | excel表头不能为空      |
| 233003 | ExportExcelService | Excel data does not exist                     | excel数据不存在        |

### LdapService 导出Excel服务

**错误码头：233xxx**

| 错误码 | 模块       | 英文描述                                   | 中文描述           |
| ------ | ---------- | ------------------------------------------ | ------------------ |
| 234001 | LdapServer | LDAP server not exist                      | LDAP服务器不存在   |
| 234002 | LdapServer | Necessary parameters are not complete      | 参数不完整         |
| 234003 | LdapServer | LDAP is not successfully connected         | LDAP未连接成功     |
| 234004 | LdapServer | Domain users who are not allowed to log in | 不允许登录的域用户 |
| 234005 | LdapServer | Ldap user does not exist                   | ldap用户不存在     |
| 234006 | LdapServer | Ldap DN configuration error                | LDAP DN 配置错误   |
| 234007 | LdapServer | Adding ldap configuration failed           | 添加ldap配置失败   |
| 234008 | LdapServer | Modify dap configuration failed            | 修改dap配置失败    |
| 234009 | LdapServer | Failed to delete ldap configuration        | 删除ldap配置失败   |






### Api 服务

**错误码头：401xxx**


| 错误码 | 模块 | 英文描述                           | 中文描述         |
| ------ | ---- | ---------------------------------- | ---------------- |
| 401001 | API  | Parameters are empty               | 参数为空         |
| 401002 | API  | The Model parameter does not exist | Model参数不存在  |
| 401003 | API  | Filter Not Null                    | Filter不能为空   |
| 401004 | API  | Field Error                        | 字段不正确       |
| 401005 | API  | Primary not exist                  | 主键不存在       |
| 401006 | API  | Incorrect paging parameters        | 分页参数不正确   |
| 401007 | API  | Required parameter cannot be empty | 必填参数不能为空 |
| 401008 | API  | Function not exist                 | 方法不存在       |

