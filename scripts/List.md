# 任务队列记录

## 队列管理规则
- 每行一个任务，格式：`task_id|image_url|status|coins|time|output_url|submitted_at`
- status: `QUEUED` `RUNNING` `SUCCESS` `FAILED`
- 提交间隔5分钟，每60秒查询一次所有待完成任务的进度

## 字段说明
| task_id | 任务ID |
| image_url | 参考图URL |
| status | 当前状态 |
| coins | 消耗积分 |
| time | 耗时（秒） |
| output_url | 生成结果URL |
| submitted_at | 提交时间 |

---

- 每行一个任务，格式：`task_id|image_url|status|coins|time|output_url|submitted_at`
|task_id|任务ID||||
|image_url|参考图URL||||
|status|当前状态||||
|coins|消耗积分||||
|time|耗时（秒）||||
|output_url|生成结果URL||||
|submitted_at|提交时间||||
2051710308296372226|https://rh-images-switch-1252422369.cos.ap-guangzhou.myqcloud.com/input/openapi/|SUCCESS||242.4|https://rh-images-1252422369.cos.ap-beijing.myqcloud.com/cfb0c510872f3c5ed5566bd144a7fbb8/output/ComfyUI_00008_pipeb_1778001064.png|2026-05-06 01:07

*最后更新：2026-05-06 01:11*