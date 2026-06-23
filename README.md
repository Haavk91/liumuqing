<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <!-- 移动端适配关键标签 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>刘沐青 - 个人简历</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", SimHei, sans-serif;
        }
        body {
            background-color: #f0f4f9;
            color: #2d3748;
            line-height: 1.75;
            padding: 30px 12px;
        }
        /* 简历容器卡片 */
        .resume-card {
            max-width: 920px;
            margin: 0 auto;
            background: #ffffff;
            border-radius: 14px;
            box-shadow: 0 4px 20px rgba(44, 62, 80, 0.1);
            overflow: hidden;
        }
        /* 顶部头部信息栏 */
        .resume-header {
            background: linear-gradient(135deg, #2b5876, #4e4376);
            color: #fff;
            padding: 42px 36px;
            display: flex;
            flex-wrap: wrap;
            gap: 32px;
            align-items: center;
        }
        .avatar-box {
            width: 125px;
            height: 125px;
            border-radius: 50%;
            background: #e2e8f0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 34px;
            color: #4a5568;
            flex-shrink: 0;
        }
        .header-text h1 {
            font-size: 34px;
            letter-spacing: 3px;
            margin-bottom: 6px;
        }
        .header-text .student-id {
            font-size: 16px;
            opacity: 0.92;
            margin-bottom: 10px;
        }
        .header-text .position {
            font-size: 17px;
            opacity: 0.85;
        }
        .contact-group {
            margin-top: 14px;
            font-size: 15px;
        }
        .contact-group span {
            display: inline-block;
            margin-right: 22px;
            margin-bottom: 6px;
        }
        /* 简历主体内容区域 */
        .resume-main {
            padding: 36px;
        }
        .section-block {
            margin-bottom: 36px;
        }
        .section-title {
            font-size: 21px;
            color: #2b5876;
            border-left: 5px solid #4e4376;
            padding-left: 14px;
            margin-bottom: 20px;
        }
        /* 经历/项目/教育通用条目样式 */
        .timeline-item {
            margin-bottom: 22px;
            padding-bottom: 18px;
            border-bottom: 1px solid #e2e8f0;
        }
        .timeline-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }
        .item-head {
            display: flex;
            justify-content: space-between;
            font-weight: 600;
            font-size: 18px;
            margin-bottom: 7px;
        }
        .item-subtitle {
            color: #64748b;
            font-size: 15px;
            margin-bottom: 9px;
        }
        .item-desc {
            font-size: 15px;
            color: #334155;
        }
        /* 技能进度条布局 */
        .skill-wrap {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
            gap: 18px;
        }
        .skill-item {
            margin-bottom: 12px;
        }
        .skill-name-row {
            display: flex;
            justify-content: space-between;
            font-size: 15px;
            margin-bottom: 5px;
        }
        .skill-bg-bar {
            width: 100%;
            height: 9px;
            background-color: #e2e8f0;
            border-radius: 5px;
            overflow: hidden;
        }
        .skill-fill-bar {
            height: 100%;
            background: linear-gradient(90deg, #2b5876, #4e4376);
            border-radius: 5px;
        }
        /* 底部区域 */
        .resume-footer {
            text-align: center;
            padding: 22px;
            border-top: 1px solid #e2e8f0;
            color: #718096;
            font-size: 14px;
            cursor: pointer;
        }
        /* 打印样式优化，打印时隐藏阴影、背景 */
        @media print {
            body {
                background: #fff;
                padding: 0;
            }
            .resume-card {
                box-shadow: none;
            }
            .resume-footer {
                display: none;
            }
        }
        /* 手机端自适应 */
        @media (max-width: 620px) {
            .resume-header {
                flex-direction: column;
                text-align: center;
                padding: 26px 18px;
            }
            .avatar-box {
                margin: 0 auto;
            }
            .header-text h1 {
                font-size: 28px;
            }
            .contact-group span {
                display: block;
                margin: 4px 0;
            }
            .resume-main {
                padding: 20px;
            }
            .item-head {
                flex-direction: column;
                gap: 4px;
            }
        }
    </style>
</head>
<body>
    <div class="resume-card">
        <!-- 头部个人信息 -->
        <div class="resume-header">
            <div class="avatar-box">头像</div>
            <div class="header-text">
                <h1>刘沐青</h1>
                <div class="student-id">学号：2025381018</div>
                <div class="position">计算机专业在校生 / Web开发爱好者</div>
                <div class="contact-group">
                    <span>📞 联系电话：138-XXXX-XXXX</span>
                    <span>📧 邮箱：liumq@student.com</span>
                    <span>📍 所在城市：XX市</span>
                </div>
                <div class="contact-group">
                    <span>💻 Github：github.com/liumq2025</span>
                    <span>🎯 求职意向：前端实习生</span>
                </div>
            </div>
        </div>

        <!-- 简历主体内容 -->
        <div class="resume-main">
            <!-- 个人简介 -->
            <div class="section-block">
                <h2 class="section-title">个人简介</h2>
                <p>我是刘沐青，学号2025381018，计算机相关专业在读学生。熟练掌握HTML、CSS、原生JavaScript，能够独立完成响应式网页开发；熟悉网页布局、简单交互逻辑编写，了解Vue基础语法。学习主动性强，善于查阅文档解决开发问题，做事细心有耐心，拥有良好团队协作意识，希望寻求前端实习岗位积累实战经验。</p>
            </div>

            <!-- 教育经历 -->
            <div class="section-block">
                <h2 class="section-title">教育经历</h2>
                <div class="timeline-item">
                    <div class="item-head">
                        <span>XX职业/本科院校</span>
                        <span>2025.09 - 至今</span>
                    </div>
                    <div class="item-subtitle">计算机科学与技术 | 在读学生</div>
                    <div class="item-desc">
                        主修课程：Web前端开发、计算机基础、数据库原理、计算机网络、JavaScript程序设计；<br>
                        在校认真学习专业课程，多次完成课程网页大作业，自主拓展前端框架相关知识。
                    </div>
                </div>
            </div>

            <!-- 校园项目 -->
            <div class="section-block">
                <h2 class="section-title">校园项目经验</h2>
                <div class="timeline-item">
                    <div class="item-head">
                        <span>班级信息展示网页</span>
                        <span>2026.03 - 2026.04</span>
                    </div>
                    <div class="item-subtitle">技术栈：HTML5 + CSS3 + 原生JS + 响应式布局</div>
                    <div class="item-desc">
                        1. 独立完成页面结构搭建，适配手机、电脑两种设备；<br>
                        2. 使用JS实现轮播图、表格数据渲染、简单表单校验功能；<br>
                        3. 优化页面样式，统一配色，解决不同浏览器基础兼容问题。
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="item-head">
                        <span>简易在线图书查询页面</span>
                        <span>2026.01 - 2026.02</span>
                    </div>
                    <div class="item-subtitle">技术栈：HTML + CSS + JavaScript</div>
                    <div class="item-desc">
                        模拟图书检索功能，通过JS数组模拟后端数据，实现关键词筛选、分页展示、书籍详情弹窗。
                    </div>
                </div>
            </div>

            <!-- 专业技能 -->
            <div class="section-block">
                <h2 class="section-title">专业技能</h2>
                <div class="skill-wrap">
                    <div class="skill-item">
                        <div class="skill-name-row">
                            <span>HTML5 / CSS3</span>
                            <span>90%</span>
                        </div>
                        <div class="skill-bg-bar">
                            <div class="skill-fill-bar" style="width:90%"></div>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name-row">
                            <span>原生JavaScript</span>
                            <span>82%</span>
                        </div>
                        <div class="skill-bg-bar">
                            <div class="skill-fill-bar" style="width:82%"></div>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name-row">
                            <span>响应式布局 / 媒体查询</span>
                            <span>85%</span>
                        </div>
                        <div class="skill-bg-bar">
                            <div class="skill-fill-bar" style="width:85%"></div>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name-row">
                            <span>Vue 基础</span>
                            <span>70%</span>
                        </div>
                        <div class="skill-bg-bar">
                            <div class="skill-fill-bar" style="width:70%"></div>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name-row">
                            <span>Git 基础版本控制</span>
                            <span>75%</span>
                        </div>
                        <div class="skill-bg-bar">
                            <div class="skill-fill-bar" style="width:75%"></div>
                        </div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-name-row">
                            <span>Figma / 切图基础</span>
                            <span>68%</span>
                        </div>
                        <div class="skill-bg-bar">
                            <div class="skill-fill-bar" style="width:68%"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 获奖与证书 -->
            <div class="section-block">
                <h2 class="section-title">荣誉与证书</h2>
                <div class="item-desc">
                    1. 全国计算机一级证书<br>
                    2. 校内Web前端课程作业优秀奖<br>
                    3. 校级学习进步奖学金
                </div>
            </div>

            <!-- 自我评价 -->
            <div class="section-block">
                <h2 class="section-title">自我评价</h2>
                <p>热爱前端开发行业，持续自学前端相关新技术；代码书写规范，注重页面美观与用户体验；遇到bug优先自主排查，具备较强自学能力；沟通温和，能够配合团队完成开发任务，愿意从实习岗位积累项目实战经验，不断提升专业技术水平。</p>
            </div>
        </div>

        <!-- 底部打印提示 -->
        <div class="resume-footer" id="printBtn">
            双击此处可打印简历 / 导出PDF文件
        </div>
    </div>

    <script>
        // 打印简历功能 JS
        const printDom = document.getElementById('printBtn');
        printDom.addEventListener('dblclick', function() {
            window.print();
        })
    </script>
</body>
</html>
