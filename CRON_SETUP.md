# 学习系统 Cron 配置指南

## 自动任务配置

### 1. 每日学习提醒（每天早上 9 点）

```bash
# 编辑 crontab
crontab -e

# 添加以下行
0 9 * * * /Users/chenggl/workspace/scripts/daily-learning-reminder.sh >> /Users/chenggl/workspace/training/daily-learning.log 2>&1
```

### 2. 每周学习报告（每周一早上 8 点）

```bash
# 添加以下行
0 8 * * 1 cd /Users/chenggl/workspace && node scripts/track-learning-progress.js report >> /Users/chenggl/workspace/training/weekly-report.log 2>&1
```

### 3. 每小时进度同步（可选）

```bash
# 添加以下行
0 * * * * cd /Users/chenggl/workspace && node scripts/track-learning-progress.js dashboard >> /Users/chenggl/workspace/training/dashboard-sync.log 2>&1
```

## 验证配置

### 检查 crontab
```bash
crontab -l
```

### 查看日志
```bash
# 查看今日学习日志
tail -f /Users/chenggl/workspace/training/daily-learning.log

# 查看每周报告日志
tail -f /Users/chenggl/workspace/training/weekly-report.log
```

### 手动测试
```bash
# 测试每日学习提醒
/Users/chenggl/workspace/scripts/daily-learning-reminder.sh

# 测试学习进度追踪
node scripts/track-learning-progress.js

# 测试学习路径计算
node scripts/calculate-learning-path.js
```

## 学习记录命令

### 记录学习会话
```bash
# 基本用法
node scripts/track-learning-progress.js log <技能名> <分钟数>

# 示例
node scripts/track-learning-progress.js log "FFmpeg 视频处理" 60
node scripts/track-learning-progress.js log "商业洞察" 45 "阅读行业报告"
```

### 查看学习状态
```bash
# 查看总体进度
node scripts/track-learning-progress.js status

# 查看特定技能进度
node scripts/track-learning-progress.js status "FFmpeg 视频处理"
```

### 生成报告
```bash
# 生成每周报告
node scripts/track-learning-progress.js report

# 更新 Dashboard 数据
node scripts/track-learning-progress.js dashboard
```

## 文件位置

- **学习计划**: `/Users/chenggl/workspace/training/personalized-learning-plan.md`
- **学习报告**: `/Users/chenggl/workspace/training/learning-path-report.md`
- **进度日志**: `/Users/chenggl/workspace/training/learning-progress-log.json`
- **每周报告**: `/Users/chenggl/workspace/training/weekly-learning-report.md`
- **Dashboard 数据**: `/Users/chenggl/workspace/dashboard/public/data/learning-progress.json`

## 故障排除

### 问题：Cron 不执行
**解决**：
1. 检查 cron 服务是否运行：`sudo systemctl status cron`
2. 确保脚本有执行权限：`chmod +x scripts/*.sh`
3. 检查日志：`grep CRON /var/log/syslog`

### 问题：Node.js 找不到
**解决**：
在 crontab 中使用完整路径：
```bash
which node
# 输出：/opt/homebrew/bin/node

# 更新 crontab
0 9 * * * /opt/homebrew/bin/node /Users/chenggl/workspace/scripts/calculate-learning-path.js
```

### 问题：权限错误
**解决**：
确保工作空间目录可写：
```bash
ls -la /Users/chenggl/workspace/training/
chmod 755 /Users/chenggl/workspace/training/
```

## 最佳实践

1. **每天固定时间学习** - 建议早上 9 点或晚上 8 点
2. **记录每次学习** - 使用 log 命令记录学习会话
3. **每周回顾** - 查看每周报告调整学习计划
4. **持续改进** - 根据 ROI 调整优先级

---

_配置完成后，系统将自动追踪你的学习进度！_
