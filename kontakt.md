---
layout: page
title: Kontakt
permalink: /kontakt/
sitemap: true
description: Nehmen Sie jetzt Kontakt zur Hausverwaltung Marco Müller in Hannover auf – per Telefon, E-Mail oder Kontaktformular. Persönlich, zuverlässig und schnell erreichbar.
keywords: Kontakt Hausverwaltung Hannover, Hausverwaltung Marco Müller, Immobilienverwaltung Kontakt, Kontaktformular Hausverwaltung, Hausverwalter Hannover kontaktieren, Telefon Immobilienverwaltung, E-Mail Hausverwalter Hannover, Verwaltung Hannover Kontaktaufnahme, persönliche Hausverwaltung Hannover, Kontakt Immobilienservice Hannover, Hausverwalter Anfrage
---
<section style="max-width: 900px; margin: auto; padding: 2rem; font-family: sans-serif; text-align: center;">
    <h1 style="margin-bottom: 2rem;">Kontaktieren Sie uns</h1>

    <div style="display: flex; flex-direction: column; align-items: center; gap: 2rem;">
        <div class="fade-in" style="animation-delay: 0.2s;">
            <p>
                <strong>Hausverwaltung Marco Müller</strong><br>
                Markgrafstraße 29<br>
                30419 Hannover<br>
                Telefon: <a href="tel:+4951151544113">0511 - 515 44 113</a><br>
                E-Mail: <a href="mailto:info@hausverwaltung-marcomueller.de">info@hausverwaltung-marcomueller.de</a>
            </p>
        </div>

        <div class="fade-in" style="background: #f9f9f9; padding: 2rem; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1); width: 100%; max-width: 600px; animation-delay: 0.8s;">
            <form action="/kontakt/kontakt_aufnehmen.php" method="POST" id="hv-kontaktformular" style="display: flex; flex-direction: column; gap: 1rem;">
                <div style="display: flex; flex-direction: column; text-align: left;">
                    <label for="name">Vor- und Nachname</label>
                    <input type="text" id="name" name="name" required style="padding: 0.75rem; border: 1px solid #ccc; border-radius: 5px;">
                </div>

                <div style="display: flex; flex-direction: column; text-align: left;">
                    <label for="email">Ihre E-Mail-Adresse</label>
                    <input type="email" id="email" name="email" required style="padding: 0.75rem; border: 1px solid #ccc; border-radius: 5px;">
                </div>

                <div style="display: flex; flex-direction: column; text-align: left;">
                    <label for="nachricht">Ihre Nachricht</label>
                    <textarea id="nachricht" name="nachricht" rows="6" required style="padding: 0.75rem; border: 1px solid #ccc; border-radius: 5px;"></textarea>
                </div>

                <div hidden>
                    <label for="kontakt-website">Bitte leer lassen</label>
                    <input type="text" id="kontakt-website" name="kontakt_website" autocomplete="off" tabindex="-1">
                </div>
                <fieldset style="border: 1px solid #ccc; border-radius: 5px; text-align: left; min-width: 0;">
                    <legend>Spamschutz: Bitte multiplizieren</legend>
                    <p id="rechenaufgabe" hidden style="align-items: center; gap: .6rem; margin: .25rem 0 .75rem; font-size: 1.3rem;">
                        <img id="zahl-links" width="47" height="53" style="vertical-align: middle;" alt="Erste Ziffer">
                        <span>×</span>
                        <img id="zahl-rechts" width="47" height="53" style="vertical-align: middle;" alt="Zweite Ziffer">
                    </p>
                    <p id="rechenstatus" role="status">Die Rechenaufgabe wird geladen.</p>
                    <input type="hidden" name="aufgaben_id" id="aufgaben-id">
                    <label for="sicherheitsantwort">Ergebnis</label>
                    <input type="text" id="sicherheitsantwort" name="sicherheitsantwort" required disabled
                        inputmode="numeric" pattern="[0-9]{1,2}" maxlength="2" autocomplete="off"
                        style="width: 4rem; margin-left: .5rem; padding: .5rem;">
                    <button id="neue-aufgabe" type="button" disabled style="margin-left: .5rem;">Neue Aufgabe</button>
                    <p>Falls Sie die Bildaufgabe nicht nutzen können: <a href="mailto:info@hausverwaltung-marcomueller.de">per E-Mail</a>
                        oder <a href="tel:+4951151544113">telefonisch</a> Kontakt aufnehmen.</p>
                    <noscript><p>Für die Rechenaufgabe wird JavaScript benötigt.</p></noscript>
                </fieldset>

                <button type="submit" id="kontakt-absenden" disabled style="padding: 1rem; background-color: #0057b8; color: white; font-weight: bold; border: none; border-radius: 5px; cursor: pointer; transition: background-color 0.3s;">
                    Nachricht senden
                </button>
            </form>
        </div>
    </div>
</section>

<script>
(() => {
    const form = document.getElementById('hv-kontaktformular');
    const aufgabe = document.getElementById('rechenaufgabe');
    const status = document.getElementById('rechenstatus');
    const token = document.getElementById('aufgaben-id');
    const antwort = document.getElementById('sicherheitsantwort');
    const senden = document.getElementById('kontakt-absenden');
    const neu = document.getElementById('neue-aufgabe');
    const links = document.getElementById('zahl-links');
    const rechts = document.getElementById('zahl-rechts');
    async function laden() {
        token.value = '';
        antwort.value = '';
        antwort.disabled = senden.disabled = neu.disabled = true;
        aufgabe.hidden = true;
        status.textContent = 'Die Rechenaufgabe wird geladen.';
        try {
            const url = new URL(form.action);
            url.searchParams.set('aufgabe', '1');
            const r = await fetch(url, { credentials: 'same-origin', cache: 'no-store' });
            if (r.status === 429) {
                status.textContent = 'Bitte warten Sie kurz, bevor Sie eine neue Aufgabe laden.';
                return;
            }
            if (!r.ok) throw new Error('Aufgabe nicht verfügbar');
            const d = await r.json();
            if (typeof d.id !== 'string' || !/^[0-9a-f]{32}$/.test(d.id)
                || ![d.links, d.rechts].every(s => typeof s === 'string' && s.startsWith('data:image/png;base64,'))) {
                throw new Error('Ungültige Aufgabe');
            }
            links.src = d.links;
            rechts.src = d.rechts;
            aufgabe.hidden = false;
            token.value = d.id;
            status.textContent = 'Geben Sie das Ergebnis der Multiplikation ein.';
            antwort.disabled = senden.disabled = false;
        } catch {
            status.textContent = 'Die Aufgabe konnte nicht geladen werden. Bitte erneut versuchen oder E-Mail bzw. Telefon nutzen.';
        } finally {
            neu.disabled = false;
        }
    }
    neu.addEventListener('click', laden);
    window.addEventListener('pageshow', event => { if (event.persisted) laden(); });
    laden();
})();
</script>

<style>
    button:hover {
        background-color: #004499;
    }

    /* Basis-Animation */
    .fade-in {
        opacity: 0;
        transform: translateY(20px);
        animation: fadeInAnimation 1s ease-out forwards;
    }

    /* Keyframes */
    @keyframes fadeInAnimation {
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }
</style>
