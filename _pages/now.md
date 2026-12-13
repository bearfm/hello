---
layout: page
title: 此时此刻的我
permalink: /now/
comments: true
image: https://cos.ezradio.net/theme/hinow.avif?imageSlim
---

<div class="row justify-content-between">
<div class="col-md-8 pe-5">

<blockquote>我坐在椅子上，看日出复活；<br/>我坐在夕阳里，看城市的衰弱；<br/>我摘下一片叶子，让它代替我，<br/>谁要离开？离开这座城市呢？还是这个世界？</blockquote>

<h2>随手记录最真实的自己</h2>

<div class="now-timeline">
    {% for item in site.data.now reversed %}
    <div class="now-item">
        <div class="now-date">
        <span class="btn btn-outline-warning btn-sm">{{ item.date }}</span>
        </div>
        <div class="now-content">
        {{ item.content }}
        </div>
    </div>
    {% endfor %}
</div>

</div>

<div class="col-md-4">

<div class="sticky-top sticky-top-80">
<h5>See the Difference</h5>

<p>本页面灵感来源于</p>

<a target="_blank" href="https://nownownow.com/" class="btn btn-warning">Nownownow.com</a>

</div>
</div>
</div>
