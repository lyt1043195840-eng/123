# 双人小账本

使用 GitHub Pages 和 Supabase。打开 Settings → Pages，选择 Deploy from a branch → main / (root)。

软件中「设置」注册及登录。首次注册需确认邮件。创建共享账本并将邀请码私下发给对象；对方使用独立账号加入。请先用测试账单验证增删改和同步，再输入实际账单。

默认每日预算 3000 日元，家庭收入及分类预算为 0，避免在公开仓库泄露个人财务信息，请在软件内设置。每日预算按月结转，月初清零，只有第一位消费人勾选日预算的支出参与扣减。两端前台每 20 秒尝试同步，非即时推送。同一记录同时编辑时最后成功上传者为准。定期导出备份。

GitHub Pages 启用后，请在 Supabase Authentication 的 URL Configuration 设置 Site URL 为实际站点 HTTPS URL。iPhone Safari 分享 → 添加到主屏幕。真实设备和端到端测试尚未完成。免费套餐受服务商额度与条款限制。
