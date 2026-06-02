---
name: baopo
description: 自动分析任意登录逻辑，生成可运行的批量测试脚本。支持无验证码、多步骤、任意加密算法、JSON/Form请求。仅用于授权安全测试。
argument-hint: <输入源> [输出文件]
example: |
  /check-domain login.js login_brute.py
  /check-domain https://htly.gdtspace.com/login
  /check-domain "粘贴的完整JS代码片段"
  /check-domain test01.js login_sim.js --lang node
---

# 核心分析规则（自动执行，无固定流程）
analysis_rules:
  # 1. 自动识别登录流程步骤
  step_detection:
    - 扫描所有API调用，按执行顺序排序
    - 自动识别：预检接口 → 登录接口 → 用户信息接口
    - 支持任意步骤数（1步/2步/3步+）
    - 自动跳过无关接口

  # 2. 验证码自动检测（没有就完全不生成）
  captcha_detection:
    - 搜索关键词：captcha、verify、code、checkcode
    - 检测是否有独立的验证码请求接口
    - 检测登录参数中是否包含captcha字段
    - 未检测到 → 整个验证码逻辑完全删除
    - 检测到 → 自动生成ddddocr识别+错误重试逻辑

  # 3. 加密算法自动识别
  encryption_detection:
    - 自动识别：AES/RSA/DES/SM4/MD5/SHA/PBKDF2/HMAC
    - 自动提取：密钥、盐、IV、迭代次数、填充方式
    - 支持Node.js(node-forge)和Python(pycryptodome)两种实现
    - 自动生成1:1复刻的加密函数

  # 4. 请求格式自动识别
  request_format_detection:
    - 自动识别：application/json、application/x-www-form-urlencoded
    - 自动生成对应的请求头和编码逻辑
    - 支持自定义请求头和Cookie

# 生成脚本的灵活模板
script_template: |
  #!/usr/bin/env {lang}
  # -*- coding: utf-8 -*-
  # 自动生成的登录测试脚本 | 仅用于授权安全测试
  {compliance_notice}

  # ===================== 自动生成的配置区 =====================
  const BASE_URL = "{base_url}";
  const SECURITY_PATH = "{security_path}";
  const ENCRYPTION_SALT = "{encryption_salt}";

  const COMMON_HEADERS = {common_headers};

  # ===================== 工具函数 =====================
  {utility_functions}

  # ===================== 自动生成的加密函数 =====================
  {encryption_functions}

  # ===================== 自动生成的API请求函数 =====================
  {api_functions}

  # ===================== 核心登录流程（自动按步骤生成） =====================
  async function login(username, password) {{
    console.log("═".repeat(60));
    console.log("  登录测试");
    console.log("═".repeat(60));
    console.log(`  服务器 : ${BASE_URL}${SECURITY_PATH}`);
    console.log(`  用户   : ${username}`);
    console.log("");

    {login_steps}

    console.log("");
    console.log("═".repeat(60));
    console.log("  ✅ 登录流程完成");
    console.log("═".repeat(60));

    return {{ token }};
  }}

  # ===================== 批量测试主程序 =====================
  {main_program}

# 支持的输出语言
supported_languages:
  - python
  - nodejs

# 自动适配的登录流程类型
supported_login_flows:
  - 单步登录（直接POST账号密码）
  - 两步登录（预检 → 登录）
  - 三步登录（验证码 → 登录 → 获取用户信息）
  - 多步骤登录（任意数量接口）
  - 无验证码登录
  - 有验证码登录
  - 动态密钥登录
  - 加密参数登录

# 错误处理规则（自动适配）
error_handling:
  - 400/401/403：账号密码错误 → 标记失败，换下一个
  - 404/500/502：服务器错误 → 自动重试3次
  - 429：请求频率限制 → 自动休眠5秒后重试
  - 验证码错误 → 自动重新获取验证码重试
  - 账号锁定 → 自动跳过该账号
  - 响应非JSON → 自动添加文本解析逻辑

# 合规提示
compliance_notice: |
  # 重要声明：
  # 本脚本仅用于授权的安全测试和渗透测试
  # 禁止用于任何未授权的访问、破解和攻击行为
  # 使用本脚本产生的一切法律责任由使用者自行承担