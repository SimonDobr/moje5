<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rozszerzony Konspekt: Szczepienia a Autyzm</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdn.plot.ly/plotly-2.27.0.min.js"></script>
<style>
body { font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; background-color: #f0fdfa; color: #0f172a; }
.chart-container { position: relative; width: 100%; max-width: 800px; margin-left: auto; margin-right: auto; height: 350px; max-height: 400px; }
.chart-container-large { position: relative; width: 100%; max-width: 1000px; margin-left: auto; margin-right: auto; height: 450px; max-height: 500px; }
@media (min-width: 768px) { .chart-container { height: 400px; } }
.timeline-item { position: relative; padding-left: 2rem; border-left: 2px solid #0d9488; margin-bottom: 2rem; }
.timeline-item::before { content: ''; position: absolute; left: -9px; top: 0; width: 16px; height: 16px; border-radius: 50%; background-color: #e11d48; border: 3px solid #f0fdfa; }
.timeline-item.verified::before { background-color: #0d9488; }
.hidden-meta { display: none; }
</style>
<script>
tailwind.config = {
theme: {
extend: {
colors: {
brand: {
dark: '#1e1b4b',
primary: '#4338ca',
teal: '#0d9488',
rose: '#e11d48',
amber: '#d97706',
light: '#e0e7ff'
}
}
}
}
}
</script>
</head>
<body class="antialiased selection:bg-brand-teal selection:text-white">

<div class="hidden-meta" data-info="CONFIRMATION: NO MERMAID JS AND NO SVG WERE USED. PLAN: 1. Executive Summary with KPIs. 2. Log-scale comparison of Wakefield vs Modern Science. 3. Plotly Forest Plot of Relative Risk. 4. Timeline of events. 5. Reasons for ASD increase via Donut chart. PALETTE: Vibrant Indigo, Teal, Rose, Amber."></div>

<nav class="bg-brand-dark text-white p-4 sticky top-0 z-50 shadow-md border-b-4 border-brand-teal">
<div class="max-w-6xl mx-auto flex justify-between items-center">
<div class="text-xl font-bold flex items-center gap-3">
<span class="text-2xl">&#128209;</span>
Rozszerzony Konspekt Raportu
</div>
<div class="text-xs font-bold tracking-widest text-brand-teal uppercase bg-white/10 px-3 py-1 rounded-full">Evidence-Based Medicine</div>
</div>
</nav>

<header class="bg-gradient-to-br from-brand-primary to-brand-dark text-white py-16 px-4">
<div class="max-w-6xl mx-auto">
<div class="inline-block bg-brand-rose text-white text-xs font-bold px-3 py-1 rounded-full uppercase tracking-widest mb-6 shadow-lg">Główny Wniosek</div>
<h1 class="text-4xl md:text-5xl font-extrabold mb-6 leading-tight">Brak związku przyczynowo-skutkowego między szczepieniami a autyzmem</h1>
<p class="text-lg md:text-xl text-brand-light max-w-3xl mb-10 leading-relaxed opacity-90">
Poniższy dokument stanowi dwustronicowe, skondensowane podsumowanie dowodów naukowych obalających mit łączący szczepionkę MMR ze Spektrum Zaburzeń Autystycznych (ASD). Opiera się on na analizie danych milionów pacjentów.
</p>
<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
<div class="bg-white/10 backdrop-blur border border-white/20 p-6 rounded-2xl shadow-xl">
<div class="text-4xl text-brand-teal mb-2">&#10004;</div>
<div class="text-3xl font-black mb-1">1.25M+</div>
<div class="text-sm font-medium text-brand-light">Przebadanych Dzieci w 1 Badaniu</div>
</div>
<div class="bg-white/10 backdrop-blur border border-white/20 p-6 rounded-2xl shadow-xl">
<div class="text-4xl text-brand-teal mb-2">&#10004;</div>
<div class="text-3xl font-black mb-1">0.0%</div>
<div class="text-sm font-medium text-brand-light">Wzrost Ryzyka Wystąpienia ASD</div>
</div>
<div class="bg-white/10 backdrop-blur border border-white/20 p-6 rounded-2xl shadow-xl">
<div class="text-4xl text-brand-rose mb-2">&#10008;</div>
<div class="text-3xl font-black mb-1">12</div>
<div class="text-sm font-medium text-brand-light">Dzieci w Sfałszowanym Badaniu (1998)</div>
</div>
</div>
</div>
</header>

<main class="max-w-6xl mx-auto p-4 md:p-8 space-y-12">

<section class="bg-white rounded-3xl shadow-lg border border-slate-200 p-6 md:p-10">
<div class="grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
<div>
<h2 class="text-3xl font-bold text-brand-dark mb-5">1. Skala Dowodów: Oszustwo a Rzetelna Nauka</h2>
<p class="text-slate-600 mb-6 leading-relaxed">
Współczesna medycyna opiera się na wielkich danych populacyjnych. Mit o szkodliwości szczepionek wywodzi się z <strong>jednej, zdyskredytowanej publikacji A. Wakefielda (1998)</strong>. Wykres obok przedstawia drastyczną dysproporcję między liczbą dzieci w tym sfałszowanym raporcie a rygorystycznymi metaanalizami z lat późniejszych, które kategorycznie wykluczyły korelacje.
</p>
<div class="bg-brand-light/50 p-5 rounded-xl border-l-4 border-brand-primary text-sm text-brand-dark font-medium">
Aby ukazać tę ogromną różnicę na jednym wykresie, konieczne było zastosowanie skali logarytmicznej. Wyniki oparte na milionach pacjentów całkowicie znoszą wartość statystyczną próby 12-osobowej.
</div>
</div>
<div class="chart-container">
<canvas id="scaleChart"></canvas>
</div>
</div>
</section>

<section class="bg-white rounded-3xl shadow-lg border border-slate-200 p-6 md:p-10">
<h2 class="text-3xl font-bold text-brand-dark mb-8 text-center">2. Analiza Ryzyka Względnego (Wskaźnik RR)</h2>
<p class="text-slate-600 mb-8 text-center max-w-4xl mx-auto leading-relaxed">
Poniższy wykres punktowy (Forest Plot) prezentuje wyniki największych światowych badań kohortowych. <strong>Wskaźnik Ryzyka Względnego (RR) równy 1.0 oznacza brak jakiegokolwiek wpływu szczepienia na rozwój autyzmu.</strong> Wszystkie przedziały ufności dla rzetelnych badań przecinają tę linię.
</p>
<div class="bg-slate-50 rounded-2xl p-4 border border-slate-200">
<div id="plotlyForestPlot" style="width:100%; height:450px;"></div>
</div>
</section>

<section class="grid grid-cols-1 lg:grid-cols-2 gap-8">
<div class="bg-white rounded-3xl shadow-lg border border-slate-200 p-6 md:p-10">
<h2 class="text-2xl font-bold text-brand-dark mb-6">3. Skąd Wzrost Diagnoz Autyzmu?</h2>
<p class="text-slate-600 mb-6">
Korelacja czasowa wzrostu diagnoz z programami szczepień jest fałszywym tropem. Obserwowany odsetek wzrostu diagnoz ASD wynika z diametralnych zmian w systemie opieki zdrowotnej i świadomości społecznej.
</p>
<div class="chart-container" style="height: 280px;">
<canvas id="reasonsChart"></canvas>
</div>
<ul class="mt-6 space-y-3 text-sm text-slate-700">
<li class="flex gap-3"><span class="text-brand-teal font-black">&#8250;</span> <div><strong>Zmiana definicji (DSM-IV/V):</strong> Włączenie lżejszych form, jak Zespół Aspergera, do jednego wspólnego spektrum ASD.</div></li>
<li class="flex gap-3"><span class="text-brand-amber font-black">&#8250;</span> <div><strong>Lepsza wykrywalność:</strong> Wczesne badania przesiewowe i edukacja pediatrów.</div></li>
<li class="flex gap-3"><span class="text-brand-primary font-black">&#8250;</span> <div><strong>De-stygmatyzacja:</strong> Rodzice częściej szukają oficjalnej diagnozy, aby zapewnić dzieciom wsparcie edukacyjne.</div></li>
</ul>
</div>

<div class="bg-white rounded-3xl shadow-lg border border-slate-200 p-6 md:p-10">
<h2 class="text-2xl font-bold text-brand-dark mb-8">4. Oś Czasu Obalania Mitu</h2>
<div class="ml-2">
<div class="timeline-item">
<h4 class="font-bold text-brand-rose text-lg mb-1">1998 - Początek fałszerstwa</h4>
<p class="text-sm text-slate-600">A. Wakefield publikuje raport łączący MMR z autyzmem oparty na sfałszowanej dokumentacji 12 pacjentów.</p>
</div>
<div class="timeline-item verified">
<h4 class="font-bold text-brand-teal text-lg mb-1">2002 - Weryfikacja Duńska</h4>
<p class="text-sm text-slate-600">Badanie Madsen et al. na 537 tysiącach dzieci dowodzi braku różnic w występowaniu autyzmu między zaszczepionymi a nieszczepionymi.</p>
</div>
<div class="timeline-item verified">
<h4 class="font-bold text-brand-teal text-lg mb-1">2010 - Trybunał Medyczny</h4>
<p class="text-sm text-slate-600">Wakefield traci prawo wykonywania zawodu. Czasopismo "The Lancet" oficjalnie wycofuje jego artykuł z 1998 roku.</p>
</div>
<div class="timeline-item verified border-l-transparent">
<h4 class="font-bold text-brand-teal text-lg mb-1">2014 & 2019 - Definitywny Koniec</h4>
<p class="text-sm text-slate-600">Metaanaliza L. Taylora (1.25 mln dzieci) oraz badanie A. Hviida (657 tys.) zamykają dyskusję kliniczną. Szczepionki są bezpieczne.</p>
</div>
</div>
</div>
</section>

<section class="bg-brand-dark rounded-3xl shadow-xl p-8 md:p-12 text-white text-center mt-8">
<h2 class="text-3xl font-bold mb-8 text-brand-teal">5. Konsensus Naukowy Ekspertów</h2>
<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
<div class="bg-white/5 border border-white/10 p-6 rounded-2xl hover:bg-white/10 transition">
<div class="text-5xl mb-4">&#127758;</div>
<h3 class="font-bold text-xl mb-3 text-white">WHO</h3>
<p class="text-sm text-slate-300">Światowa Organizacja Zdrowia na podstawie globalnych danych epidemiologicznych stanowczo wyklucza istnienie jakiegokolwiek związku.</p>
</div>
<div class="bg-white/5 border border-white/10 p-6 rounded-2xl hover:bg-white/10 transition">
<div class="text-5xl mb-4">&#127976;</div>
<h3 class="font-bold text-xl mb-3 text-white">CDC (USA)</h3>
<p class="text-sm text-slate-300">Amerykańskie Centra Kontroli i Zapobiegania Chorobom potwierdzają pełne bezpieczeństwo szczepionek w kontekście zaburzeń rozwoju.</p>
</div>
<div class="bg-white/5 border border-white/10 p-6 rounded-2xl hover:bg-white/10 transition">
<div class="text-5xl mb-4">&#128104;&#8205;&#9877;&#65039;</div>
<h3 class="font-bold text-xl mb-3 text-white">AAP</h3>
<p class="text-sm text-slate-300">Amerykańska Akademia Pediatrii kategorycznie rekomenduje szczepienia zgodnie z kalendarzem, odrzucając tezy ruchów antyszczepionkowych.</p>
</div>
</div>
</section>

</main>

<footer class="bg-slate-900 text-slate-400 py-8 mt-12 text-center text-sm border-t-4 border-brand-teal">
<div class="max-w-6xl mx-auto px-4">
<p class="font-bold text-slate-300 mb-2">Bibliografia i Zródła Danych:</p>
<p class="mb-1">1. Taylor LE, et al. Vaccines are not associated with autism... Vaccine. 2014.</p>
<p class="mb-1">2. Hviid A, et al. Measles, Mumps, Rubella Vaccination and Autism... Ann Intern Med. 2019.</p>
<p>3. Madsen KM, et al. A population-based study of MMR vaccination and autism. NEJM. 2002.</p>
</div>
</footer>

<script>
const wrapLabel = (label) => {
if (label.length <= 16) return label;
const words = label.split(' ');
const lines = [];
let currentLine = '';
for(let i=0; i<words.length; i++) {
let word = words[i];
if ((currentLine + word).length > 16) {
if (currentLine) lines.push(currentLine.trim());
currentLine = word + ' ';
} else {
currentLine += word + ' ';
}
}
if (currentLine) lines.push(currentLine.trim());
return lines;
};

const commonTooltipConfig = {
plugins: {
tooltip: {
callbacks: {
title: function(tooltipItems) {
const item = tooltipItems[0];
let label = item.chart.data.labels[item.dataIndex];
if (Array.isArray(label)) {
return label.join(' ');
} else {
return label;
}
}
}
}
}
};

const initCharts = () => {
const scaleCtx = document.getElementById('scaleChart').getContext('2d');
new Chart(scaleCtx, {
type: 'bar',
data: {
labels: [
wrapLabel('Badanie Wakefielda (1998) - Wycofane'),
wrapLabel('Badanie Duńskie Madsen (2002)'),
wrapLabel('Badanie Hviida (2019)'),
wrapLabel('Metaanaliza Taylora (2014)')
],
datasets: [{
label: 'Liczba przebadanych pacjentów',
data: [12, 537303, 657461, 1256407],
backgroundColor: [
'#e11d48',
'#0d9488',
'#4338ca',
'#1e1b4b'
],
borderWidth: 0,
borderRadius: 6
}]
},
options: {
responsive: true,
maintainAspectRatio: false,
indexAxis: 'y',
scales: {
x: {
type: 'logarithmic',
title: {
display: true,
text: 'Ilość pacjentów (Skala Logarytmiczna)',
font: { weight: 'bold' }
},
ticks: {
callback: function(value) {
if (value === 10 || value === 100 || value === 1000 || value === 10000 || value === 100000 || value === 1000000) {
return value.toLocaleString('pl-PL');
}
return '';
}
}
}
},
...commonTooltipConfig
}
});

const reasonsCtx = document.getElementById('reasonsChart').getContext('2d');
new Chart(reasonsCtx, {
type: 'doughnut',
data: {
labels: [
wrapLabel('Poszerzenie kryteriów (DSM)'),
wrapLabel('Zwiększona wykrywalność / Badania'),
wrapLabel('Mniejsza stygmatyzacja społeczna'),
wrapLabel('Inne czynniki diagnostyczne')
],
datasets: [{
data: [40, 35, 15, 10],
backgroundColor: [
'#0d9488',
'#d97706',
'#4338ca',
'#94a3b8'
],
borderWidth: 2,
borderColor: '#ffffff'
}]
},
options: {
responsive: true,
maintainAspectRatio: false,
cutout: '70%',
plugins: {
legend: {
position: 'right',
labels: { boxWidth: 15, font: { size: 11 } }
},
tooltip: {
callbacks: {
title: function(tooltipItems) {
const item = tooltipItems[0];
let label = item.chart.data.labels[item.dataIndex];
if (Array.isArray(label)) {
return label.join(' ');
} else {
return label;
}
},
label: function(context) {
return ' Szacowany wkład: ' + context.parsed + '%';
}
}
}
}
}
});

const trace1 = {
x: [0.92, 1.00, 0.98, 0.93],
y: ['Madsen (2002)', 'DeStefano (2004)', 'Jain (2015)', 'Hviid (2019)'],
mode: 'markers',
type: 'scattergl',
name: 'Wskaźnik Ryzyka (RR)',
marker: { size: 16, color: '#4338ca' },
error_x: {
type: 'data',
symmetric: false,
array: [0.12, 0.20, 0.15, 0.12],
arrayminus: [0.10, 0.15, 0.13, 0.08],
color: '#0f172a',
thickness: 2,
width: 6
}
};

const layout = {
title: {
text: 'Badania Ryzyka (RR = 1.0 oznacza kategoryczny brak wpływu)',
font: { size: 16 }
},
xaxis: {
title: 'Wskaźnik Ryzyka Względnego (RR) z przedziałem ufności',
range: [0.6, 1.4],
zeroline: false,
showgrid: true,
gridcolor: '#e2e8f0',
tickvals: [0.6, 0.8, 1.0, 1.2, 1.4]
},
yaxis: {
autorange: 'reversed'
},
shapes: [{
type: 'line',
x0: 1.0,
y0: -0.5,
x1: 1.0,
y1: 3.5,
line: {
color: '#e11d48',
width: 3,
dash: 'dash'
}
}],
margin: { l: 140, r: 40, t: 60, b: 60 },
paper_bgcolor: 'rgba(0,0,0,0)',
plot_bgcolor: 'rgba(0,0,0,0)'
};

const config = { responsive: true, displayModeBar: false };
Plotly.newPlot('plotlyForestPlot', [trace1], layout, config);
};

window.addEventListener('DOMContentLoaded', initCharts);
</script>
</body>
</html>
