<p class="section-sub">أرفقتُ لكِ أغنية Those Eyes للفنان New West؛ يمكنكِ تشغيلها من المشغّل الرسمي هنا.</p>
      <div class="music-card">
        <h3>Those Eyes — New West</h3>
        <p>اضغطي تشغيل للاستماع إلى الأغنية.</p>
        <iframe src="https://www.youtube-nocookie.com/embed/b_CpWmkhwq0?rel=0" title="New West - Those Eyes (Official Video)" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
      </div>
    </section>
    <footer>صُنعت هذه الليلة خصيصًا ليُمنى <span style="color:#e9c98d">✦</span> لتبقى ذكرى جميلة.</footer>
  </div>
  <script>
    // Reveal sections gently as they enter the screen.
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('show');
          observer.unobserve(entry.target);
        }
      });
    }, {threshold: 0.12});
    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

    // Soft floating petals; no countdown or timer is used.
    const symbols = ['✿','❀','✧'];
    function makePetal(){
      const petal = document.createElement('span');
      petal.className = 'petal';
      petal.textContent = symbols[Math.floor(Math.random()*symbols.length)];
      petal.style.left = Math.random()*100 + 'vw';
      petal.style.fontSize = (12 + Math.random()*16) + 'px';
      petal.style.setProperty('--drift', (Math.random()*160-80) + 'px');
      petal.style.animationDuration = (9 + Math.random()*8) + 's';
      document.body.appendChild(petal);
      petal.addEventListener('animationend', () => petal.remove());
    }
    if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      setInterval(makePetal, 1100);
    }
  </script>
</body>
</html>
