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
<form id="applyForm" action="https://formlm.me/api/v3/share/2Pe6j0r88k8InlWoRTDkhCXj3NpxvHifWNXjxhy2HPJNh8/form" method="POST" enctype="application/x-www-form-urlencoded" class="mt-4">
  <div class="mb-3">
    <label for="site_name" class="form-label">网站名称 <span class="text-danger">*</span></label>
    <input type="text" class="form-control" id="site_name" name="site_name" placeholder="你的网站叫什么" required>
  </div>
  
  <div class="mb-3">
    <label for="site_url" class="form-label">网站地址 <span class="text-danger">*</span></label>
    <input type="url" class="form-control" id="site_url" name="site_url" placeholder="https://" required>
  </div>
  
  <div class="mb-3">
    <label for="site_icon" class="form-label">网站图标</label>
    <input type="url" class="form-control" id="site_icon" name="site_icon" placeholder="Gravatar 或 favicon 图片地址">
  </div>
  
  <div class="mb-3">
    <label for="site_intro" class="form-label">网站简介</label>
    <textarea class="form-control" id="site_intro" name="site_intro" rows="5" placeholder="一句话介绍你的网站"></textarea>
  </div>
  
  <!-- 蜜罐反垃圾字段，保持隐藏，不要改 name -->
  <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off" aria-hidden="true">
  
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
        e.preventDefault();                       // 关键：阻止页面跳转

        if (btn) { btn.disabled = true; btn.dataset.origin = btn.value || btn.innerText; btn.value = btn.innerText = '提交中...'; }

        // 用 URLSearchParams，保持和原表单一致的 x-www-form-urlencoded 格式
        const data = new URLSearchParams(new FormData(form));

        try {
            const res = await fetch(form.action, {
                method: 'POST',
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
                body: data
            });

            const json = await res.json();

            if (json.code === 200) {
                form.reset();
                form.style.display = 'none';
                document.getElementById('successMsg').style.display = 'block';
            } else {
                alert('提交失败：' + (json.msg || '请重试'));
                if (btn) { btn.disabled = false; btn.value = btn.innerText = btn.dataset.origin; }
            }
        } catch (err) {
            alert('网络异常，请检查后重试');
            if (btn) { btn.disabled = false; btn.value = btn.innerText = btn.dataset.origin; }
        }
    });
</script>
</div>
</div>
</div>
