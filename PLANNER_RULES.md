# Planner Rules

## Schedule
- Time zone: `Asia/Shanghai`.
- User-confirmed daily workday begins at **08:00** from 2026-11-22 onward, including weekends and holidays. Fixed classes or declared personal/travel blackouts count as occupied time; do not invent a study event inside them just to mark 08:00.
- User-confirmed **hard daily stop: 22:30**. End all studying, research, RoboCup and other optional productive work no later than this time; calendar events should end at or before 22:30 unless the user explicitly changes this rule.
- Do not extend productivity past 22:30 to recover missed work or meet a deadline without a **new explicit user override**. Preserve meals, recovery and adequate sleep, especially before exams or flights. No work inside an explicit travel blackout.
- Prefer **19:00-22:00** as a normal work window.
- Weekends are treated like weekdays unless the user says otherwise.
- Fixed classes/exams are hard constraints; avoid overlaps and keep transition buffer.
- Keep at least **3 hours/day** for meals, entertainment and recovery.
- From 2026-11-22, English is **an explicit mandatory daily calendar training item**, not hidden free time. Through 2026-12-12 prioritize written **CET-6** score: listening (weakness), timed reading, translation/writing and error review, typically 60–75 min each day plus full-length mocks when feasible. Protect daily completion, do not count ordinary coursework or spoken technical English as CET-6 practice. Make a realistic special-case time for declared blackouts; never schedule over a fixed course. Reassess post-exam English plan afterward.

## Authorization and horizon
- Before the user says **“落到日程”** / **“落实日程”**: discuss and negotiate only.
- After that phrase: write the agreed plan to `schedule.ics`.
- By default, only write events inside the **current Monday-Sunday week**.
- Future-week blocks are allowed only when a major assignment/project cannot reasonably finish otherwise.

## Homework and course catch-up
- User-confirmed completion/submission **overrides** stale 学在浙大 todo state. Do not reschedule a task the user says is finished.
- User-confirmed ZJU rule (2026-10-26): when an item disappears from 学在浙大's synced pending-homework list, treat it as **successfully submitted**. Remove redundant homework/submission reminders; no extra receipt verification is needed. This applies to 学在浙大 homework only, and explicit user updates take priority.
- Ordinary homework: **max 2.5 h total per assignment** unless renegotiated.
- Dedicated catch-up/reinforcement: **about 2 h max per course per week** by default.
- Prefer concise, execution-oriented blocks over long planning sessions.

## Protection of targeted course review
- When the user reports missed or poorly understood course content, schedule a concrete 60-90 minute catch-up **before their next attended class** of that course, grounded in the actual lecture PPTs and finished by doing representative problems and correction notes. Do not automatically sacrifice these sessions when increasing project time.
- User-confirmed full completion of a review or assignment means no duplicate future time block. An explicitly suppressed assignment is excluded from future scheduling even if the LMS still shows a todo; do not falsely mark a suppressed item as submitted.

## Exams
- Every known exam gets dedicated review time.
- Review titles must name specific content, not just “复习”.
- With past papers, calibrate: topic weight, recurring question types, standard procedures, timing and common traps.
- Default progression: knowledge map/formulas → topic problems → timed paper → error repair → final recall sheet.

## Major assignments / open-ended projects
- Spend roughly **30-40%** of expected effort on requirements, framing, architecture, alternatives, innovation design and feasibility checking before full implementation.
- Innovation should be meaningful, testable and tied to a clear benefit; do not force novelty for novelty’s sake.
- Use milestone outputs: requirements → design/innovation → feasibility → implementation/experiment → draft → revision → final.

## Independent robotics research and personal life (effective 2026-12-02)
- User has left the original laboratory and RoboCup SSL. Do not schedule future Qizhen/original laboratory work, RoboCup development or team meetings unless explicitly requested anew. Preserve past calendar history. SRTP multi-robot work is limited to actual remaining responsibilities; no default weekly quota.
- Before CET-6 on 2026-12-12, aim for roughly 4–6 hours/week of independent robotics exploration, without forcing a fixed research topic. WALL-E, miniature bio-inspired locomotion and low-cost autonomous systems are candidate platforms; investigate feasible research questions, literature, safe prototypes and reproducible experiments.
- After CET-6, reassess the user's course/exam workload. Ordinary-week planning reference (not minimum quota): course work 18h, independent robotics research 8h, robotics systems foundations 4h, English 3.5h, creative interests 3h, excluding fixed classes. No automatic recurring blocks based on these estimates.
- Preserve at least half a day per week entirely free of planned work, daily meals and recovery, and flexible creative time (video editing, normally 2–3h/week, optional). Place creative sessions after primary work where practical; no creative output or publication KPI. Do not replace every canceled project hour with work.
- Prioritize sustainable skill growth, academic results, freedom and well-being over maximizing research hours or prestige. Retain the 08:00–22:30 scheduling window and protected CET-6 training until the exam.
- Use concrete learning and research outputs (a candidate question, literature comparison, reproducible experiment or documented blocker) rather than invented progress or compulsory project commitments.

## Declared travel blackout
- When the user explicitly blocks travel dates, treat the entire inclusive date range as **no academic/research/project work** and create an all-day absence block; move existing optional work before departure or after return. **Exception:** if the user subsequently explicitly authorizes some laptop-based work during those days, the newer authorization supersedes the blackout for those personal work sessions only. Keep the trip itself shown as an all-day *transparent* informational event (not a blocking opaque event), preserve flights/conference/transport and rest, schedule portable software/reading/analysis tasks in flexible windows, and avoid hardware power-on or on-site experiments.
- Do not delete official class source records or cancel team-wide meetings: hide only the user's conflicting imported class occurrences and use recurrence exceptions for their personal standing meetings. Record any genuine missed-class catch-up before the next attended session.
- Never infer flight airport, return flight clock time or ground transportation departure without explicit evidence. Reserve reasonable packing and transit preparation, plus sleep before early flights.

## Research
- Research blocks must name a concrete output/evidence, not vague “do research”.
- Prefer end-to-end evidence: working chain, reproducible baseline, curve, experiment note, validated interface, etc.

## Course materials and solutions
- Automatically retrieved course/homework material may be stored in this repo.
- Formal solution PDFs are stored by course:
  - `course_materials/<课程>/solutions/<作业>_标准解答.pdf`
  - editable source under `course_materials/<课程>/solutions/source/`
- Keep `course_materials/README.md` as the cross-course index.
- Formal solution style: standard exam-answer format, clear derivation, numbered subproblems, concise reasoning, final answers clearly marked.
- PDF filenames default to Chinese (as the user explicitly requested). Use English-only filenames solely when a real compatibility issue requires it.

## Personal development exploration
- Reserve about **1 hour every week** for deliberate exploration of the user's longer-term study/research/career direction.
- This should be a real Schedule block by default, not merely hidden free time.
- The block is for open exploration rather than immediate deliverables: new robotics directions, research questions, tools, technical trends, or possible future project areas.
- Keep it lightweight and curiosity-driven; do not let it crowd out urgent coursework or active project milestones.

## Interest learning
- When the week still has genuine spare capacity after fixed courses, deadlines, current research priorities, rest, and the protected English hour, optional blocks may be used for personal-interest learning.
- Current interest areas include:
  - **智能语音 / voice assistant project**
  - **网络层学习**
- Interest blocks should stay optional and should preferably produce a small concrete result (prototype, note, experiment, or concept map) rather than passive browsing.

## Modern Control Theory review
- Every **Modern Control Theory class actually attended** should receive a separate **1.5-hour post-class review/understanding block**.
- Do not merge that review block into homework time. Homework and post-class understanding are separate purposes.
- Preferred review flow: closed-book knowledge skeleton -> check PPT/notes -> hand-derive key formulas -> 1 representative problem -> remaining-gap list.
- If a Modern Control class is explicitly skipped/cancelled, do not create a post-class review block for that class.


## 学在浙大同步与标准解答（长期默认）
- 传感与检测等课程的最新课件若在末页布置“作业/讨论”，即使独立的学在浙大待办列表没有列出，也应从当期课程官方 material 活动读取原始幻灯片，严格区分明确“作业”和“讨论”，只依据确切的 PPT 内容撰写、计算与核验参考解答，不可用旧版文档代替最新版本。
- 用户明确要求：**以后每次检查或更新学在浙大作业时，同步处理适合解题的新增作业的标准参考答案 PDF**；不要只更新待办或日程。优先从课程平台同步到 `course_materials/<课程>/homework/` 的真实附件逐题读取，再求解、独立核算数值/符号、生成可编辑 TeX 和完整 PDF、渲染检查，并归档 `course_materials/<课程>/solutions/source/` 及 `solutions/`，更新 `course_materials/README.md`。
- 若新增任务是**上传成绩证明、实机实验、在线提交、团队协作等非传统解题任务**，不能编造“标准答案”。应提供提交检查表、实验方案或可复现参考脚本；未实测或未经平台提交的状态不得伪称完成。
- 学在浙大系统待办状态可能滞后，永远以用户确认的**已完成、已提交或不再排程**为优先。对新作业核对截止时间、是否需要做题、现有日程有无空档，普通作业默认不超过 2.5 小时；在指定截止前完成和自检。
- 不要声称已自动后台生成；若需在对话之外定时检查与通知，必须由有效的计划任务或仓库自动流程支持。
