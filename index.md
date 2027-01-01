---
layout: page
title: Homepage
---

<style>
/* =========================================
   Mingxiang Li — Academic Homepage
   ========================================= */

.ml-home {
    --accent: #194b75;
    --accent-hover: #8b2635;
    --text: #252b32;
    --muted: #5f6974;
    --line: #dce3e9;
    --soft: #f3f6f9;
    color: var(--text);
    font-family: Georgia, "Times New Roman", serif;
    font-size: 17px;
    line-height: 1.72;
    overflow-wrap: break-word;
}

.ml-home * {
    box-sizing: border-box;
}

.ml-home a {
    color: var(--accent);
    text-decoration: none;
    transition: color 0.18s ease;
}

.ml-home a:hover {
    color: var(--accent-hover);
    text-decoration: underline;
    text-underline-offset: 3px;
}

.ml-home a:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 3px;
}

.ml-home h2 {
    color: #173b59;
    font-family: Georgia, "Times New Roman", serif;
    font-size: 1.48em;
    font-weight: normal;
    letter-spacing: 0.1px;
    line-height: 1.35;
    margin: 38px 0 19px;
    padding-bottom: 8px;
    border-bottom: 1px solid var(--line);
    scroll-margin-top: 80px;
}

.ml-home p {
    margin: 0 0 15px;
}

.ml-home strong {
    font-weight: 600;
}

/* Personal introduction */

.ml-profile {
    display: flow-root;
    margin-bottom: 12px;
}

.ml-profile .profile-photo {
    float: right;
    width: 220px;
    max-width: 36%;
    height: auto;
    margin: 4px 0 20px 30px;
    border-radius: 4px;
    display: block;
}

.ml-profile .ml-intro {
    margin-top: 0;
    font-size: 1.04em;
}

.ml-profile .ml-research {
    margin-top: 16px;
}

.ml-home .ml-label {
    color: #173b59;
    font-weight: bold;
}

.ml-contact {
    margin-top: 20px;
    font-size: 0.97em;
    line-height: 1.9;
}

.ml-contact a {
    overflow-wrap: anywhere;
}

.ml-links {
    margin-top: 4px;
}

.ml-separator {
    color: #a0aab4;
    padding: 0 9px;
}

/* Quick navigation */

.ml-nav {
    display: flex;
    flex-wrap: wrap;
    gap: 6px 23px;
    margin: 18px 0 28px;
    padding: 13px 0;
    border-top: 1px solid var(--line);
    border-bottom: 1px solid var(--line);
    font-family: -apple-system, BlinkMacSystemFont,
                 "Helvetica Neue", Arial, sans-serif;
    font-size: 0.84em;
    font-weight: 500;
}

/* Academic experience */

.ml-entry {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    column-gap: 22px;
    margin: 0 0 18px;
    align-items: start;
}

.ml-institution {
    font-weight: 600;
}

.ml-position {
    font-size: 0.95em;
    color: var(--muted);
    margin-top: 1px;
}

.ml-date {
    font-size: 0.91em;
    color: var(--muted);
    white-space: nowrap;
    padding-top: 3px;
    font-variant-numeric: tabular-nums;
}

/* Publications */

.ml-papers ol {
    margin: 0;
    padding-left: 1.75em;
}

.ml-papers ol > li {
    padding-left: 7px;
    margin-bottom: 23px;
    line-height: 1.58;
}

.ml-papers ol > li::marker {
    color: #65788a;
    font-size: 0.93em;
    font-variant-numeric: tabular-nums;
}

.ml-papers li p {
    margin: 0;
}

.ml-papers strong {
    color: #243d54;
    font-weight: bold;
}

.ml-papers .authors {
    display: block;
    color: var(--muted);
    font-size: 0.94em;
    margin-top: 2px;
}

.ml-papers .journal {
    display: block;
    margin-top: 3px;
    font-size: 0.96em;
}

.ml-papers .note {
    display: block;
    color: var(--muted);
    font-size: 0.88em;
    margin-top: 6px;
    line-height: 1.55;
}

.ml-papers a[href*="arxiv.org/abs/"],
.ml-papers a[href$=".pdf"]:not(.plain-link) {
    display: inline-block;
    margin: 6px 5px 0 0;
    padding: 2px 8px;
    border: 1px solid #d4e0eb;
    border-radius: 3px;
    background: #f5f8fb;
    color: #27557c;
    font-family: -apple-system, BlinkMacSystemFont,
                 "Helvetica Neue", Arial, sans-serif;
    font-size: 0.76em;
    font-weight: 500;
    line-height: 1.65;
    vertical-align: middle;
    white-space: nowrap;
    text-decoration: none;
    transition: background 0.18s ease, color 0.18s ease;
}

.ml-papers a[href$=".pdf"]:not(.plain-link) {
    color: #853d43;
    background: #fcf6f6;
    border-color: #ead9da;
}

.ml-papers a[href*="arxiv.org/abs/"]:hover {
    background: #194b75;
    color: white;
    border-color: #194b75;
}

.ml-papers a[href$=".pdf"]:not(.plain-link):hover {
    background: #853d43;
    color: white;
    border-color: #853d43;
}

.ml-home .math {
    font-family: "STIX Two Math", "Cambria Math",
                 "Times New Roman", serif;
    white-space: nowrap;
}

.ml-home .math sup,
.ml-home .math sub {
    font-size: 0.75em;
    line-height: 0;
}

.ml-home .ml-back {
    text-align: right;
    margin: 26px 0 12px;
    font-size: 0.85em;
    font-family: -apple-system, BlinkMacSystemFont,
                 "Helvetica Neue", Arial, sans-serif;
}

/* Mobile devices */

@media screen and (max-width: 650px) {
    .ml-home {
        font-size: 16px;
        line-height: 1.65;
    }

    .ml-profile .profile-photo {
        float: none;
        width: 185px;
        max-width: 70%;
        margin: 5px auto 24px;
    }

    .ml-home h2 {
        font-size: 1.36em;
        margin-top: 32px;
    }

    .ml-entry {
        grid-template-columns: 1fr;
        row-gap: 2px;
        margin-bottom: 17px;
    }

    .ml-date {
        font-size: 0.87em;
        padding-top: 0;
        white-space: normal;
    }

    .ml-nav {
        gap: 7px 17px;
        font-size: 0.85em;
    }

    .ml-papers ol {
        padding-left: 1.45em;
    }

    .ml-papers ol > li {
        padding-left: 4px;
        margin-bottom: 21px;
    }

    .ml-papers a[href*="arxiv.org/abs/"],
    .ml-papers a[href$=".pdf"]:not(.plain-link) {
        padding: 3px 8px;
        font-size: 0.8em;
    }
}

@media print {
    .ml-nav,
    .ml-back {
        display: none;
    }

    .ml-home {
        color: black;
        font-size: 11pt;
    }

    .ml-papers li,
    .ml-entry {
        break-inside: avoid;
    }

    .ml-home a {
        color: black;
    }
}
</style>

<div class="ml-home" id="ml-top" markdown="1">

<div class="ml-profile">

<img src="{{ '/assets/images/lmx.jpg' | relative_url }}"
     alt="Mingxiang Li"
     class="profile-photo">

<p class="ml-intro">
I am a <strong>Research Assistant Professor</strong> in the
Department of Applied Mathematics at
<strong>The Hong Kong Polytechnic University</strong> (PolyU).
</p>

<p>
I received my Ph.D. in Mathematics from Nanjing University
in June 2024. Before joining PolyU, I was a Postdoctoral
Fellow at The Chinese University of Hong Kong (CUHK).
</p>

<p class="ml-research">
<span class="ml-label">Research Interests.</span>
My research lies in geometric analysis, conformal geometry,
and nonlinear elliptic PDEs. I am particularly interested in
<i>Q</i>-curvature, higher-order conformally covariant operators,
and the interplay between curvature, geometry, and topology
on complete Riemannian manifolds.
</p>

<div class="ml-contact">
<span class="ml-label">Email:</span>
<a href="mailto:mingxiang.li@polyu.edu.hk">mingxiang.li@polyu.edu.hk</a>

<div class="ml-links">
<a href="https://scholar.google.com/citations?hl=zh-CN&amp;user=p1q3zRUAAAAJ">Google Scholar</a>
<span class="ml-separator">·</span>
<a href="https://orcid.org/0000-0002-6565-9864">ORCID</a>
</div>
</div>

</div>

<nav class="ml-nav" aria-label="Homepage sections">
<a href="#employment">Employment</a>
<a href="#education">Education</a>
<a href="#preprints">Preprints</a>
<a href="#publications">Publications</a>
<a href="#survey">Survey</a>
</nav>

<h2 id="employment">Employment</h2>

<div class="ml-entry">
<div>
<div class="ml-institution">The Hong Kong Polytechnic University</div>
<div class="ml-position">Research Assistant Professor</div>
</div>
<div class="ml-date">2 Sep 2026 – Present</div>
</div>

<div class="ml-entry">
<div>
<div class="ml-institution">The Chinese University of Hong Kong</div>
<div class="ml-position">Postdoctoral Fellow</div>
</div>
<div class="ml-date">2 Sep 2024 – 1 Sep 2026</div>
</div>

<h2 id="education">Education</h2>

<div class="ml-entry">
<div>
<div class="ml-institution">Nanjing University</div>
<div class="ml-position">Ph.D. in Mathematics</div>
</div>
<div class="ml-date">Sep 2019 – Jun 2024</div>
</div>

<div class="ml-entry">
<div>
<div class="ml-institution">Université Paul Sabatier (Toulouse III)</div>
<div class="ml-position">Visiting Ph.D. Student</div>
</div>
<div class="ml-date">Oct 2022 – Aug 2023</div>
</div>

<div class="ml-entry">
<div>
<div class="ml-institution">Nanjing University</div>
<div class="ml-position">Bachelor's Degree</div>
</div>
<div class="ml-date">Sep 2015 – Jun 2019</div>
</div>

<div class="ml-papers" markdown="1">

<h2 id="preprints">Preprints</h2>

1. Fundamental group and <i>Q</i>-curvature on open four-manifolds.<br>
   [arXiv:2611.19234](https://arxiv.org/abs/2611.19234)

1. Remarks on prescribed scalar curvature functions.
   <span class="authors">With <a href="https://anhngq.wordpress.com/edocument/publications/">Quoc Anh Ngo</a> and Xingwang Xu.</span>
   [arXiv:2610.19667](https://arxiv.org/abs/2610.19667)

1. A Cheng-Yau type estimate for positive biharmonic functions.
   <span class="authors">With Guosheng Jiang and <a href="https://wang-zhehui.github.io">Zhehui Wang</a>.</span>
   [arXiv:2609.05965](https://arxiv.org/abs/2609.05965)

1. A counterexample to a strong maximum principle for the sixth-order GJMS operator.
   <span class="authors">With <a href="https://liuwei-gong.github.io">Liuwei Gong</a> and Juncheng Wei.</span>
   [arXiv:2608.24148](https://arxiv.org/abs/2608.24148)

1. On the proof of Bray's conjecture.
   <span class="authors">With <a href="https://yzxumin.github.io">Xumin Jiang</a> and <a href="https://wang-zhehui.github.io">Zhehui Wang</a>.</span>
   [arXiv:2608.20215](https://arxiv.org/abs/2608.20215)

1. On the positivity of Yamabe invariant and Paneitz operator.<br>
   [arXiv:2608.09279](https://arxiv.org/abs/2608.09279)

1. Bonnet-Myers type theorems for <i>Q</i>-curvature on four-manifolds.
   <span class="authors">With <a href="https://yzxumin.github.io">Xumin Jiang</a> and <a href="https://wang-zhehui.github.io">Zhehui Wang</a>.</span>
   [arXiv:2607.25343](https://arxiv.org/abs/2607.25343)

1. A sharp isoperimetric inequality and the top order <i>Q</i>-curvature.
   <span class="authors">With Xingwang Xu.</span>
   [arXiv:2607.06951](https://arxiv.org/abs/2607.06951)

1. On a new region for the Lane-Emden conjecture in higher dimensions.
   <span class="authors">With Kui Li and Juncheng Wei.</span>
   [arXiv:2510.06613](https://arxiv.org/abs/2510.06613)
   <span class="note">Submitted to a Chinese-language journal. See also the <a class="plain-link" href="https://github.com/openai/math/blob/main/preprints/The-Subcritical-Henon-Lane-Emden-Conjecture-September-24-2026/paper.pdf">subsequent preprint by OpenAI</a>.</span>

1. On geometry of <span class="math"><i>Q</i><sub><i>g</i></sub><sup>(2<i>k</i>)</sup></span>-curvature.
   <span class="authors">With Juncheng Wei and Xingwang Xu.</span>
   [arXiv:2506.20165](https://arxiv.org/abs/2506.20165)

1. Existence of complete conformal metrics on <span class="math">ℝ<sup><i>n</i></sup></span> with prescribed <i>Q</i>-curvature.
   <span class="authors">With <a href="https://math.ecnu.edu.cn/en/facultydetailen.html?uid=bma">Biao Ma</a>.</span>
   [arXiv:2503.23689](https://arxiv.org/abs/2503.23689)

1. The total <i>Q</i>-curvature, volume entropy and polynomial growth polyharmonic functions (II).<br>
   [arXiv:2408.03640](https://arxiv.org/abs/2408.03640)

1. Conformal metrics with finite total <i>Q</i>-curvature revisited.<br>
   [arXiv:2405.09872](https://arxiv.org/abs/2405.09872)

<div class="ml-back">
<a href="#ml-top">↑ Back to top</a>
</div>

<h2 id="publications">Publications</h2>

1. Volume growth and integral curvature bound for non-negatively curved three-manifolds.
   <span class="authors">With <a href="https://sites.google.com/view/pychanmath/home">Pak-Yeung Chan</a> and <a href="https://sites.google.com/view/mcleemath/home">Man-Chun Lee</a>.</span>
   <span class="journal"><strong>College Mathematics</strong>, to appear. Special volume in memory of L.-F. Tam.</span>
   [PDF]({{ '/assets/pdf/Chan-Lee-Li-26-CM.pdf' | relative_url }})
   [arXiv:2609.24096](https://arxiv.org/abs/2609.24096)

1. Higher order Bol's inequality and its applications.
   <span class="authors">With Juncheng Wei.</span>
   <span class="journal"><strong>Acta Math. Sin. (Engl. Ser.)</strong>, to appear.</span>
   [arXiv:2308.11388](https://arxiv.org/abs/2308.11388)

1. Obstructions to prescribed <i>Q</i>-curvature of complete conformal metrics on <span class="math">ℝ<sup><i>n</i></sup></span>.
   <span class="journal"><strong>Rev. Mat. Iberoam.</strong> 42 (2026), no. 1, 75–94.</span>
   [PDF]({{ '/assets/pdf/Li-26-RMI.pdf' | relative_url }})
   [arXiv:2401.03457](https://arxiv.org/abs/2401.03457)

1. On positivity of the <i>Q</i>-curvatures of conformal metrics.
   <span class="authors">With Xingwang Xu.</span>
   <span class="journal"><strong>J. Funct. Anal.</strong> 289 (2025), no. 8, Paper No. 111011, 23 pp.</span>
   [PDF]({{ '/assets/pdf/Li-Xu-25-JFA.pdf' | relative_url }})
   [arXiv:2402.16277](https://arxiv.org/abs/2402.16277)

1. Asymptotic behavior of conformal metrics with null <i>Q</i>-curvature.
   <span class="journal"><strong>J. Geom. Anal.</strong> 35 (2025), no. 5, Paper No. 145.</span>
   [PDF]({{ '/assets/pdf/Li-25-JGA.pdf' | relative_url }})
   [arXiv:2308.12656](https://arxiv.org/abs/2308.12656)

1. A remark on the Case-Gursky-Vétois identity and its applications.
   <span class="authors">With Juncheng Wei.</span>
   <span class="journal"><strong>Proc. Amer. Math. Soc.</strong> 153 (2025), no. 8, 3417–3430.</span>
   [PDF]({{ '/assets/pdf/Li-Wei-25-PAMS.pdf' | relative_url }})
   [arXiv:2410.09393](https://arxiv.org/abs/2410.09393)

1. A new invariant on 3-dimensional manifolds and applications.
   <span class="authors">With Yuxin Ge and Zhao Lian.</span>
   <span class="journal"><strong>Commun. Contemp. Math.</strong> 27 (2025), no. 5, 2450036.</span>
   [PDF]({{ '/assets/pdf/Ge-Li-Lian-25-CCM.pdf' | relative_url }})

1. The total <i>Q</i>-curvature, volume entropy and polynomial growth polyharmonic functions.
   <span class="journal"><strong>Advances in Mathematics</strong> 450 (2024), Paper No. 109768.</span>
   [PDF]({{ '/assets/pdf/Li-24-AdV.pdf' | relative_url }})
   [arXiv:2306.15623](https://arxiv.org/abs/2306.15623)

1. A Liouville-type theorem in conformally invariant equations.
   <span class="journal"><strong>Math. Ann.</strong> 389 (2024), no. 3, 2499–2517.</span>
   [PDF]({{ '/assets/pdf/Li-24-Math-Ann.pdf' | relative_url }})
   [arXiv:2306.15754](https://arxiv.org/abs/2306.15754)

1. Asymptotic behavior of conformal metrics on torus.
   <span class="authors">With Xingwang Xu.</span>
   <span class="journal"><strong>Discrete Contin. Dyn. Syst.</strong> 44 (2024), no. 5, 1376–1394.</span>
   [PDF]({{ '/assets/pdf/Li-Xu-23-DCDS.pdf' | relative_url }})

1. A note on prescribed <i>Q</i>-curvature.
   <span class="journal"><strong>Pacific J. Math.</strong> 319 (2022), no. 1, 181–188.</span>
   [PDF]({{ '/assets/pdf/Li-22-Pacific.pdf' | relative_url }})

1. A flow approach to mean field equation.
   <span class="authors">With Xingwang Xu.</span>
   <span class="journal"><strong>Calc. Var. Partial Differential Equations</strong> 61 (2022), no. 4, Paper No. 143.</span>
   [PDF]({{ '/assets/pdf/Li-Xu-22-CVPDE.pdf' | relative_url }})

1. On Gaussian curvature flow.
   <span class="authors">With Xuezhang Chen, Zirui Li and Xingwang Xu.</span>
   <span class="journal"><strong>J. Differential Equations</strong> 294 (2021), 178–250.</span>
   [PDF]({{ '/assets/pdf/Chen-Li-Li-Xu-21-JDE.pdf' | relative_url }})

<div class="ml-back">
<a href="#ml-top">↑ Back to top</a>
</div>

<h2 id="survey">Survey</h2>

1. Starting with the triangle（从三角形说起）.
   <span class="authors">With Xingwang Xu.</span>
   <span class="journal">数学所讲座·2018. 北京：科学出版社，2022.</span>
   [Publisher](https://book.sciencereading.cn/shop/book/Booksimple/show.do?id=BE1F127A2A383A182E053020B0A0AA2E7000)

</div>

<div class="ml-back">
<a href="#ml-top">↑ Back to top</a>
</div>

</div>
