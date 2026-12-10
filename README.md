const fs = require('node:fs');

const path = 'outputs/README.md';
const original = fs.readFileSync(path, 'utf8').replace(/\r\n/g, '\n');
const header = original.slice(0, original.indexOf('</div>') + '</div>'.length);
const footer = original.slice(original.lastIndexOf('\n<div align="center">') + 1);
const portfolio = 'https://portfolio-56yl.onrender.com/';
const github = 'https://github.com/vsathvika-0405';

function image(src, alt, width = '') {
  return `<img${width ? ` width="${width}"` : ''} src="${src.replaceAll('&', '&amp;')}" alt="${alt}" />`;
}

function badge(label, color, logo, style = 'flat-square') {
  const text = encodeURIComponent(label.replaceAll('-', '--'));
  const brand = logo ? `&logo=${logo}&logoColor=white` : '';
  return image(`https://img.shields.io/badge/${text}-${color}?style=${style}${brand}`, label.replaceAll('&', '&amp;'));
}

function action(label, url, color, logo) {
  return `<a href="${url}">${badge(label, color, logo, 'for-the-badge')}</a>`;
}

function panel(title, subtitle, color, size = 62) {
  const content = `&text=${encodeURIComponent(title)}&desc=${encodeURIComponent(subtitle)}`;
  const params = `type=rounded&color=0:111827,100:${color}&height=196&fontColor=FFFFFF&fontSize=${size}&fontAlignY=38&descSize=36&descAlignY=72`;
  return image(`https://capsule-render.vercel.app/api?${params}${content}`, `${title} · ${subtitle}`, '100%');
}

const projects = [
  ['Learning Path Generator', 'EDUCATION  /  MAR 2026', '4338CA', 'project-learning-path', 'Turns a learning goal into a personalized, multi-day study roadmap.', [['Generative AI', '4338CA'], ['External APIs', '334155']]],
  ['Podcast Generator', 'AUDIO PRODUCTION  /  MAR 2026', '0F766E', 'project-podcast', 'Writes a podcast script and converts it into audio through a text-to-speech API.', [['Generative AI', '4338CA'], ['Text-to-speech', '0F766E']]],
  ['Newsletter Automation', 'NEWS CURATION  /  JAN 2026', '1D4ED8', 'project-newsletter', 'Collects AI and tech news, summarizes it with Gemini, and sends a daily Gmail digest.', [['n8n', 'B42348', 'n8n'], ['Google Gemini', '1D4ED8', 'googlegemini'], ['RSS', '334155', 'rss']]],
  ['LinkedIn Post Automation', 'PUBLISHING  /  DEC 2025', '6D28D9', 'project-linkedin-posts', 'Organizes content in Sheets, drafts with Gemini, and publishes through the LinkedIn API.', [['n8n', 'B42348', 'n8n'], ['Google Sheets', '047857', 'googlesheets'], ['LinkedIn API', '1D4ED8']]],
];

function projectCard([title, subtitle, color, anchor, description, skills]) {
  const url = `${portfolio}#${anchor}`;
  return `    <td width="50%" valign="top">
      <a href="${url}">${panel(title, subtitle, color)}</a>
      <p>${description}</p>
      <p>${skills.map(skill => badge(...skill)).join(' ')}</p>
      <p>${action('View case study', url, color)}</p>
    </td>`;
}

function skillCard(title, icons, labels) {
  return `    <td width="50%" align="center" valign="top">
      <h3>${title}</h3>
      <p>${image(`https://skillicons.dev/icons?i=${icons}`, labels, 144)}</p>
      <p><strong>${labels}</strong></p>
    </td>`;
}

const body = `
<p align="center">
  <a href="#about-me">About</a> ·
  <a href="#selected-projects">Projects</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#experience-and-education">Experience</a> ·
  <a href="#coding-and-achievements">Achievements</a>
</p>

## About me

<table>
  <tr>
    <td width="58%" valign="top">
      <h3>From an idea to a working workflow</h3>
      <p>I’m a Computer Science student specializing in AI and machine learning. I like building workflows that take a task from start to finish, from planning what to study to producing audio and publishing content.</p>
      <p>${badge('Generative AI', '4338CA')} ${badge('API integration', '1D4ED8')} ${badge('Workflow automation', '0F766E')}</p>
    </td>
    <td width="42%" valign="top">
      <h3>At a glance</h3>
      <p>📍 <strong>Hyderabad, India</strong><br />🎓 Institute of Aeronautical Engineering</p>
      <p>${badge('B.Tech · AI and ML', '4338CA')} ${badge('Expected May 2027', '0F766E')}</p>
    </td>
  </tr>
</table>

## Selected projects

<table>
  <tr>
${projects.slice(0, 2).map(projectCard).join('\n')}
  </tr>
  <tr>
${projects.slice(2).map(projectCard).join('\n')}
  </tr>
</table>

### How the automations work

\`\`\`mermaid
flowchart LR
    A["Learning goal"] --> B("AI and external APIs") --> C["Multi-day study plan"]
    D["AI-generated script"] --> E("Text-to-speech API") --> F["Podcast audio"]
    G["RSS feeds"] --> H("Gemini summaries") --> I["Daily Gmail digest"]
    J["Google Sheets"] --> K("Gemini draft") --> L["LinkedIn API publishing"]
    classDef input fill:#312e81,stroke:#a5b4fc,color:#ffffff,stroke-width:2px
    classDef process fill:#1e3a8a,stroke:#93c5fd,color:#ffffff,stroke-width:2px
    classDef result fill:#134e4a,stroke:#5eead4,color:#ffffff,stroke-width:2px
    class A,D,G,J input
    class B,E,H,K process
    class C,F,I,L result
\`\`\`

### Developer Portfolio

<table>
  <tr>
    <td width="43%"><a href="${portfolio}">${panel('Developer Portfolio', 'TYPESCRIPT  /  LIVE SITE', '0F766E')}</a></td>
    <td valign="middle">
      <p>Explore the case studies, switch between workflows in the interactive explorer, and browse the TypeScript source.</p>
      ${action('Live site', portfolio, '0F766E')} ${action('Source code', `${github}/Portfolio`, '24292F', 'github')}
    </td>
  </tr>
</table>

## Tech stack

<table>
  <tr>
${skillCard('Programming', 'java,py,js', 'Java · Python · JavaScript')}
${skillCard('Frontend', 'html,css,react', 'HTML · CSS · React')}
  </tr>
  <tr>
${skillCard('Data and version control', 'mysql,git', 'MySQL · Git')}
${skillCard('Developer tools', 'vscode,eclipse', 'VS Code · Eclipse')}
  </tr>
  <tr>
    <td colspan="2" align="center">
      <h3>AI and workflow integrations</h3>
      <p>${badge('Generative AI', '4338CA')} ${badge('Prompt engineering', '4338CA')} ${badge('n8n', 'B42348', 'n8n')} ${badge('Google Gemini', '1D4ED8', 'googlegemini')}</p>
      <p>${badge('RSS', '334155', 'rss')} ${badge('Gmail', 'B91C1C', 'gmail')} ${badge('Google Sheets', '047857', 'googlesheets')} ${badge('LinkedIn API', '1D4ED8')} ${badge('Text-to-speech APIs', '0F766E')}</p>
    </td>
  </tr>
</table>

## Experience and education

<table>
  <tr>
    <td width="50%" valign="top">
      ${panel('AlcoBrake', 'AI/ML INTERN  /  MAY 2025', '4338CA')}
      <p>📍 <strong>Madhapur, Telangana</strong></p>
      <p>Analyzed an internal task dashboard, including how teams used boards, lists, and drag-and-drop to coordinate work, prioritize tasks, and track status.</p>
    </td>
    <td width="50%" valign="top">
      ${panel('B.Tech CSE', 'AI AND MACHINE LEARNING', '0F766E')}
      <p>🎓 <strong>Institute of Aeronautical Engineering</strong></p>
      <p>${badge('GPA 8.23 / 10', '4338CA')} ${badge('Expected May 2027', '0F766E')}</p>
    </td>
  </tr>
</table>

### Credentials and milestones

\`\`\`mermaid
flowchart TD
    A["Jun 2024 · Frost Hacks and HashRush 1.0"]
    B["Mar 2025 · AWS Developer – Associate certificate · Infosys"]
    C["Apr 2025 · Prompt Engineering · Cognitive Class"]
    D["May 2025 · AI/ML internship · AlcoBrake"]
    E["May 2027 · Expected B.Tech graduation"]
    A --> B --> C --> D --> E
    classDef milestone fill:#312e81,stroke:#a5b4fc,color:#ffffff,stroke-width:2px
    classDef upcoming fill:#134e4a,stroke:#5eead4,color:#ffffff,stroke-width:2px
    class A,B,C,D milestone
    class E upcoming
\`\`\`

## Coding and achievements

<table>
  <tr>
    <td width="50%" align="center">${panel('50+ problems', 'LEETCODE', '4338CA', 72)}</td>
    <td width="50%" align="center">${panel('50+ problems', 'GEEKSFORGEEKS', '0F766E', 72)}</td>
  </tr>
  <tr>
    <td align="center">${panel('Best NCC Candidate', 'NATIONAL CADET CORPS', '1D4ED8')}</td>
    <td align="center">${panel('State medal winner', 'KABADDI', '6D28D9')}</td>
  </tr>
</table>

<p align="center">
  ${action('Public repositories', `${github}?tab=repositories`, '24292F', 'github')}
  ${action('GitHub activity', `${github}#js-contribution-activity`, '4338CA', 'github')}
</p>

## Let’s connect

<div align="center">
  <p><strong>Open to software development roles and projects involving AI or automation.</strong></p>
  <p>
    ${action('Connect on LinkedIn', 'https://www.linkedin.com/in/sathvikavonteru', '0A66C2')}
    ${action('Send me an email', 'mailto:vonterusathvikareddy@gmail.com', '0F766E', 'gmail')}
  </p>
</div>
`;

fs.writeFileSync(path, `${header}\n\n${body.trim()}\n\n${footer}`);
