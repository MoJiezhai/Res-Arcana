# 本地房间服务协议 1

使用 Node 24 在项目根目录运行 `node apps/server/server.js --host 127.0.0.1 --port 3000 --data-dir data`。默认地址和数据目录与旧服务相同。指定端口 0 可让操作系统分配临时端口。GET /health 返回服务名 res-arcana 和 protocolVersion 1。

POST /api 接受 UTF-8 JSON 对象，最大 4096 字节。客户端发送 protocolVersion 1。create 提交 name 和可选 variant（standard 或 draft），join 提交 code 和 name。view 携带 code、token，act 另附当前 revision 和原始 command。成功时使用 seat、room、board、names、actions；大厅的 board 为空。board 按身份投影。HTTP 错误使用 errorCode 和中文 error。

每次 create、join、act 生成 16 个密码学安全随机字节，转为 32 位小写十六进制 requestId。重试保留原始字段、字段值和身份。服务器按请求摘要核对重试，原子提交房间与回执，重复成功请求返回该身份的最新快照。客户端应接受相同或更高 revision。开发网页模式允许省略版本及请求编号，旧请求没有幂等保障。

创建或加入时，requestId 也是短期恢复秘密。服务器以它为 HMAC-SHA256 的密钥，与服务端随机 nonce 派生 256 位 token。SQLite 保存请求编号哈希、nonce、摘要和玩家 token 哈希。邀请仅分享地址及房间号。24 小时后原创建或加入请求返回 REQUEST_EXPIRED，仍保留对应座位的小型登记以防旧重试分配新身份。已持有的 token 可继续 view。动作回执超过 24 小时后由下一笔成功写事务清理，历史 revision 阻止旧动作再执行。

服务器最多保留 256 个房间，POST /api 共用每分钟 1200 次的额度。设置环境变量 RES_ARCANA_PASSWORD 后，所有 create 与 join 都要附 password。使用 HTTPS 公网入口时须独立验收 TLS。开发网页 start.bat 与 start.ps1 仅供本地回归，默认 API 模式不依赖网页文件。

常见错误包括 INVALID_TOKEN、STALE_REVISION、INVALID_ACTION、ROOM_NOT_FOUND、ROOM_FULL、REQUEST_CONFLICT、REQUEST_EXPIRED、INVALID_PASSWORD、VERSION_MISMATCH。网络中断后有原始请求的客户端可在恢复窗口内原样重试。遇到 STALE_REVISION 时刷新 view，让玩家根据最新 actions 重新决定。
