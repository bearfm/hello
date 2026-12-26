---
layout: page
title: 那些还在写博客的赛博朋克们
permalink: /friend/
comments: true
image: https://cos.ezradio.net/theme/hifriend.avif?imageSlim
---

<div class="row justify-content-between">
<div class="col-md-8 pe-5">

<blockquote>这个星球上有80亿人<br />最好的你，是不重复别人的自己</blockquote>

<p>用自己的方式分享，用自己的方式热爱，用自己的方式梦想，</p>

<p>自己的方式传递分享，用自己的方式忠于热爱，用自己的方式实现梦想…</p>

<p>这世上有和你一样渴望宁静的人，Ta们正在这里，倾听时间，书写生活。</p>

<p>请停下内心的匆忙，在网络不起眼的角落，打开那扇窗吧。</p>

<h2>致敬每一个还在坚持创作的你</h2>

<div class="row g-3 links-list">
  {% for link in site.data.links %}
  <div class="col-6 col-md-2">
    <a href="{{ link.url }}" target="_blank" rel="noopener noreferrer nofollow" class="link-card" title="{{ link.desc | default: link.name }}">
      <img src="{{ link.avatar }}" alt="{{ link.name }}" class="link-avatar" loading="lazy">
      <span class="link-name">{{ link.name }}</span>
    </a>
  </div>
  {% endfor %}
</div>

</div>

<div class="col-md-4">

<div class="sticky-top sticky-top-80">
<h5>友链请填下表</h5>
<form id="applyForm" action="https://api.web3forms.com/submit" method="POST" class="mt-4">
  <!-- 核心配置：替换为你收到的 Access Key -->
  <input type="hidden" name="access_key" value="bd2d8e1a-4490-4922-b211-9d3e4ce96b85">
  <!-- 自定义邮件标题，方便在邮箱里一眼认出 -->
  <input type="hidden" name="subject" value="【博客友链申请】收到新的友链提交">
  <!-- 发件人显示名称 -->
  <input type="hidden" name="from_name" value="博客友链助手">

  <div class="mb-3">
    <label for="site_name" class="form-label">网站名称 <span class="text-danger">*</span></label>
    <input type="text" class="form-control" id="site_name" name="网站名称" placeholder="你的网站叫什么" required>
  </div>
  
  <div class="mb-3">
    <label for="site_url" class="form-label">网站地址 <span class="text-danger">*</span></label>
    <input type="url" class="form-control" id="site_url" name="网站地址" placeholder="https://" required>
  </div>
  
  <div class="mb-3">
    <label for="site_icon" class="form-label">网站图标</label>
    <input type="url" class="form-control" id="site_icon" name="网站图标" placeholder="Gravatar 或 favicon 图片地址">
  </div>
  
  <div class="mb-3">
    <label for="site_intro" class="form-label">网站简介</label>
    <textarea class="form-control" id="site_intro" name="网站简介" rows="5" placeholder="一句话介绍你的网站"></textarea>
  </div>
  
  <!-- Web3Forms 专用蜜罐反垃圾字段，保持隐藏 -->
  <input type="checkbox" name="botcheck" class="hidden" style="display: none;">
  
  <button type="submit" class="btn btn-outline-info w-100">提交链接申请</button>
</form>

<!-- 成功提示，默认隐藏 -->
<div id="successMsg" style="display:none; text-align:center; color:#2e7d32; font-size:16px; padding:20px;">
    您的申请已经提交成功，感谢您的填写！
</div>

<script>
    const form = document.getElementById('applyForm');
    const btn  = form.querySelector('button[type="submit"], input[type="submit"]');
    form.addEventListener('submit', async function (e) {
        e.preventDefault();
        if (btn) { 
            btn.disabled = true; 
            btn.dataset.origin = btn.value || btn.innerText; 
            btn.value = btn.innerText = '提交中...'; 
        }
        const formData = new FormData(form);
        const object = Object.fromEntries(formData);
        const jsonString = JSON.stringify(object);
        try {
            const res = await fetch('https://api.web3forms.com/submit', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Accept': 'application/json'
                },
                body: jsonString
            });
            const json = await res.json();
            if (res.status === 200 && json.success) {
                form.reset();
                form.style.display = 'none';
                document.getElementById('successMsg').style.display = 'block';
            } else {
                alert('提交失败：' + (json.message || '请检查 Access Key 是否填写正确'));
                if (btn) { btn.disabled = false; btn.value = btn.innerText = btn.dataset.origin; }
            }
        } catch (err) {
            console.error('提交异常：', err);
            alert('网络异常，请检查后重试');
            if (btn) { btn.disabled = false; btn.value = btn.innerText = btn.dataset.origin; }
        }
    });
</script>
</div>
</div>
</div>
