# Stealth Overhaul — Reworked (ModDB description)

---

## English

# Stealth Overhaul — Reworked

**A complete stealth overhaul for STALKER Anomaly 1.5.2 / 1.5.3, GAMMA-ready. It starts from xcvb's classic Stealth 2.0.1 and rebuilds it: who can see you and from how far, footstep noise, a new stealth HUD, silent takedowns and corpse hiding.**

### Requirements

- STALKER Anomaly 1.5.2 or 1.5.3 (GAMMA works).
- **Modded Exes** (required).
- **MCM** (recommended; without it the default values are used).
- Optional, detected automatically: **AlifeTactics 1.3.0** and **xlibs 1.10.1**.

### Installation and incompatible mods

1. Install the archive with MO2 and choose your game (Anomaly or GAMMA), your weather mod (Atmospherics 2.69, Melancholy Weathers or another) and whether you use the Alife mods by Damian Sirbu. Without MO2, copy `gamedata` into your Anomaly folder, then the `gamedata` of each folder you need inside `options`.
2. **Disable** these mods:
   - *Stealth Overhaul - xcvb* (GAMMA's *45-*, enabled by default). This mod replaces it.
   - *G.A.M.M.A. Stealth Crash Fix*. It would replace this mod's vision system.
   - *RE:DONE Combat AI v3.0* and any other mod that requires "Stealth 2.31".
3. Place this mod **at the bottom of the MO2 list** (highest priority). It must win over:
   - *290- Atmospherics Shaders Weathers and Reshade*;
   - *NPC's can't see through foliage*;
   - *G.A.M.M.A. AI Rework*;
   - *Anti-Lag for GAMMA*, older versions only (v0.58 shares no files with this mod);
   - the translation packs *228-*, *287-* and *343-*.

A few seconds after a save loads, the mod checks its own files. If another mod replaces one of them, or the original Stealth Overhaul is still active, a message on screen names the problem and the fix. No message means everything is in place.

### Features

**Who sees you, and from how far**
- Light, distance, movement, carried weight, outfit camouflage and crouching decide how fast an NPC spots you. Your stance, weight and outfit only count when the NPC is looking at you, so NPC fights are not affected.
- Ordinary NPCs cannot spot you beyond **80 m**. **Snipers on their post** and **NPCs carrying a scoped weapon** see the full 160 m, and snipers detect you 1.3x faster. NPCs already hunting you are not limited.
- **Fog hides you.** The effect follows the live weather. In thick fog a target at 80 m keeps about 60% of its visibility; on a clear day there is almost no effect.
- **Rain hides you too:** up to 30% less detection from 50 m on in the heaviest rain, whatever you wear.
- **Experience matters:** a novice notices you at 0.85x, a legend at 1.2x.
- **Factions see differently:** Military 1.3, Mercenaries / Monolith / Sin 1.2, Duty / Freedom 1.1, Bandits 0.95, Renegades 0.9, Ecologists 0.85.
- Lights work for and against you:
  - NPCs coming from a bright area need a moment to see in the dark (0.6x).
  - Your flashlight in the face of an NPC within 25 m blinds them (0.55x) and makes them suspicious.
  - NPCs firing an unsilenced weapon are 7x more visible for 0.2 s.
  - Anyone within 7 m of a burning campfire is easier to see.
  - Ghillie suits only camouflage you on natural ground.
- Only hostile NPCs and monsters count: allies, companions and neutrals never appear on the HUD, raise alarms or investigate your noise.
- Detection runs at the same speed at any frame rate.

**Sound and noise**
- Footsteps are heard up to 3 m crouched, 10 m walking, 20 m running and 30 m sprinting. The radius grows with weight and heavy breathing (wounded, exhausted, bleeding), depends on the outfit's `noise_k`, and shrinks in rain. Artifacts change it too (gravi 1.2x, compass 0.75x).
- Only hostile factions react to your noise. Quiet sounds make them curious; loud ones alert them. Items you drop make noise when they hit the ground.
- With AlifeTactics, footstep alerts are left to AT (no double alerts), and the noise meter shows the radius AT really uses.
- Mutants smell your blood: the more you bleed, the farther they track you (up to about 60 m). They also follow your blood trail, even after you stop bleeding: running on a fresh trail, creeping when they get close, with their pack behind them. Dogs and bloodsuckers have the best noses, snorks and zombies the worst, rats ignore it. When the scent runs out they sniff around for a while. Rain washes the trail out faster, deep water cuts it, and a hungry mutant may stop to eat a fresh corpse. A message and a growl warn you when something picks up your trail.
- Visible blood (Modded Exes): a pool grows where you stand bleeding, and stepping in blood leaves bloody footprints that mutants can smell too. Pool and footprint textures by xcvb (*Blood pools with trails and steps*).

**Alarms**
- When an NPC spots you, its squadmates within 200 m are alerted. A monster that spots you alerts stalkers within 150 m. Each alarm can be turned off in MCM.
- No magic squad knowledge: with AlifeTactics, an attack you land unseen only reveals you to the NPCs who can see you or are already fighting you.

**HUD**
- **Threat indicators:** an arc around the crosshair points at every hostile stalker or monster that is noticing you and fills as their detection rises: white (noticing), amber (searching, or after you without seeing you), red (they see you).
- **Stealth panel:** status (HIDDEN / SUSPICIOUS / SEARCHING / COMPROMISED), a visibility meter and a noise meter, with a marker showing how loud you can be before the nearest hostile hears you.
- The detection meter empties about half a second after you break line of sight. Size, opacity, position and auto-hide are set in MCM, and the indicators have their own size and opacity. A worn look fits the game; it can be switched off for clean shapes. F8 toggles the noise meter.

**Stealth actions**
- **Silent knife takedowns** from behind (crouched, knife, undetected). Quests, loot and statistics count them (*Stealth Kill Detection Fix* compatible).
- **Hide bodies:** crouch next to a body and hold the hide key (F6 by default) for 3 s; an enemy that sees you interrupts it. The body stays and can be looted, but NPCs ignore it until one walks right up to it or lights it with a torch. Drag it somewhere dark first. Hidden bodies stay hidden after a save and load.
- **Blamed for a body:** if a neutral stalker investigating the body of someone from his faction sees you, the killer, his squad turns hostile.
- **Truces:** when a neutral squad turns on you, over a body or because you attacked its camp, put your weapon away and stay out of its sight. Witnesses calm down after 30 seconds and a squad with wounded after 90. A squad that has lost someone to you never forgives, and each squad forgives only once.
- **Whole-camp weapon warnings:** every neutral NPC near you tells you to lower your weapon, not only the squad leader, with one voice per campfire. Up close they keep aiming at you instead of turning away.

**NPC night vision**
- Higher-rank stalkers may own NVGs (20% for experienced, up to 100% for legends). At night they show a red dot at the eye, switch off their headlamp and see better.

**Stability and diagnostics**
- Built to survive destroyed objects, level changes and save/load; configs are DLTX patches, so they cause no file conflicts.
- A dedicated log, `appdata/logs/stealth_overhaul.log`, records every detection with all its factors, plus alarms, takedowns and performance figures. It is off by default: turn it on in MCM to report a problem and attach it, with the engine log.

**Almost every mechanic can be turned off in MCM: one section, 62 options, with Easy, Normal and Hard presets.**

### Latest updates

- **v5.45:** more HUD options and bleeding that matters with *EFT Health System*. The upper meter can show detection instead of light, threat arcs can point only roughly, and they can fade out in combat. With *EFT Health System*, bleeding now attracts mutants and makes you louder (except with AlifeTactics). A silenced shot gives you away only to the stalker you hit, not to his whole squad, and the weapon lights of *Universal Tactical Light Framework* count as your flashlight. If a takedown fails because the target may see you or is on alert, a message tells you. The key to hide a body is now F6 by default, because K also opens the skills window in GAMMA. If you already had the mod and the stealth panel is hidden on GAMMA, turn on "Stealth panel" in MCM. Fixes by Expand: AlifeTactics is recognised together with *Arena Reforged*, and the diagnostic log no longer grows without limit.
- **v5.44:** an installer, difficulty presets and darker nights. The installer adapts the mod to Anomaly or GAMMA and to your weather mod. Choose Easy, Normal or Hard, or turn on Custom balance to set every slider yourself (needed if you had customized them). Enemies usually need two to three times longer to notice you at night, and the same light no longer makes you easier to see than by day. Heavy rain makes you harder to see, camouflage now hides you better at night, and the ghillie suit works only on natural ground. The detection meter matches the real detection, and turning NPC night vision off also removes the eye dots and restores headlamps. Neutral squads now turn hostile when they catch you after finding someone you killed, and neutrals you have turned against you can calm down if you back off, unless you killed one of theirs. Without AlifeTactics, stalkers no longer ignore the items you drop. Without Useful Idiots (included in GAMMA), companions in stealth mode now fight enemies within 30 m and ignore farther ones, unless those are already fighting you. Presets and detection fixes by Expand.
- **v5.43.1:** detection rebalance. Unaware stalkers now need 3.8 times longer to notice you and alerted ones 1.5 times longer, alerted stalkers lose sight of you sooner once you break line of sight, and medium and heavy armour give you away less. New MCM settings for time to notice, movement, night brightness and armour visibility replace Luminosity, Distance and Velocity. Designed by Expand.
- **v5.43:** clearer stealth HUD and fewer unnecessary NPC alerts. The red indicator now appears only while an enemy can see you; enemies pursuing you without visual contact are shown in amber. Weak detection (adjustable) and enemies engaged with other targets are no longer displayed. Mutant sounds now alert NPCs only within 30 m and for 20 seconds (adjustable), and only hostile mutants trigger alarms. Logging is now disabled by default. Developed with Expand.
- **v5.42:** bug fixes from a code review: an expired blood trail no longer comes back when you load a save, bloody boots no longer keep an old (bandaged) trail fresh while you stand still, turning body hiding off no longer leaves bodies hidden forever, the detection meter calms down at the right speed, and the log keeps its first lines with *GAMMA Anti-Stutter*. Also: flashlight glare needs the NPC to face you within 25 m, the HUD shows SEARCHING only for dangers that come from you (or of unknown origin), an alarm duration of 0 turns the alarm off, and each monster waits 10 s between alarms.
- **v5.41:** mutants follow your blood trail, even after you stop bleeding, in packs and each species with its own nose (adjustable in MCM); blood pools and bloody footprints; and body hiding is redone: hold a key for 3 s, and NPCs can still find a hidden body. The diagnostic log works again with *GAMMA Anti-Stutter*, which silenced it. Fixes by Expand: blood scent range, NPCs look where a noise came from instead of at you through walls, the HUD survives revival mods, NPC night vision.
- **v5.40:** fixed a crash in `xr_danger.script` with AlifeTactics, and the same kind of crash is now prevented in every script.
- **v5.39:** the guards of the scientists' bunker near Yanov fight mutants again instead of letting them attack, and the threat indicators are smaller and more transparent, with a worn look (all adjustable in MCM).
- **v5.38:** the log explains instant detections (an NPC you hit unseen finds you at once).
- **v5.37:** no crash on loading a save when another mod's old vision script wins the load order.
- **v5.36:** compatibility check with an on-screen message.
- **v5.35:** fog and NPC experience affect vision.
- **v5.34:** only snipers and scoped weapons spot you from far away.
- **v5.33:** vision and hearing review. The player's stance no longer changes how NPCs see each other, a single sound no longer re-reveals you instantly, the Mercenary and Freedom faction values now apply, and the noise meter matches AlifeTactics.

The full changelog is in the README included with the mod.

---

## Español

# Stealth Overhaul — Reworked

**Una revisión completa del sigilo para STALKER Anomaly 1.5.2 / 1.5.3, lista para GAMMA. Parte del clásico Stealth 2.0.1 de xcvb y lo rehace: quién puede verte y desde qué distancia, el ruido de tus pasos, un HUD de sigilo nuevo, muertes silenciosas y la ocultación de cadáveres.**

### Requisitos

- STALKER Anomaly 1.5.2 o 1.5.3 (funciona con GAMMA).
- **Modded Exes** (obligatorio).
- **MCM** (recomendado; sin él se usan los valores por defecto).
- Opcionales, se detectan solos: **AlifeTactics 1.3.0** y **xlibs 1.10.1**.

### Instalación y mods incompatibles

1. Instala el archivo con MO2 y elige tu juego (Anomaly o GAMMA), tu mod de clima (Atmospherics 2.69, Melancholy Weathers u otro) y si usas los mods Alife de Damian Sirbu. Sin MO2, copia `gamedata` en la carpeta de Anomaly y después el `gamedata` de cada carpeta que necesites dentro de `options`.
2. **Desactiva** estos mods:
   - *Stealth Overhaul - xcvb* (el *45-* de GAMMA, activado por defecto). Este mod lo sustituye.
   - *G.A.M.M.A. Stealth Crash Fix*. Sustituiría el sistema de visión de este mod.
   - *RE:DONE Combat AI v3.0* y cualquier otro mod que necesite «Stealth 2.31».
3. Coloca este mod **al final de la lista de MO2** (máxima prioridad). Tiene que ganar a:
   - *290- Atmospherics Shaders Weathers and Reshade*;
   - *NPC's can't see through foliage*;
   - *G.A.M.M.A. AI Rework*;
   - *Anti-Lag for GAMMA*, solo las versiones antiguas (la v0.58 no comparte archivos con este mod);
   - los packs de traducción *228-*, *287-* y *343-*.

Unos segundos después de cargar una partida, el mod comprueba sus propios archivos. Si otro mod sustituye alguno, o el Stealth Overhaul original sigue activo, un mensaje en pantalla indica el problema y cómo arreglarlo. Si no sale ningún mensaje, todo está en orden.

### Características

**Quién te ve y desde qué distancia**
- La luz, la distancia, el movimiento, el peso que cargas, el camuflaje del traje y agacharte deciden lo rápido que te detecta un NPC. Tu postura, tu peso y tu traje solo cuentan cuando el NPC te mira a ti, así que no alteran los combates entre NPC.
- Los NPC normales no pueden detectarte a más de **80 m**. Los **francotiradores en su puesto** y los **NPC con un arma con mira** ven hasta 160 m, y los francotiradores te detectan 1,3 veces más rápido. Los NPC que ya te están buscando no tienen límite.
- **La niebla te oculta.** El efecto sigue al tiempo real del juego. Con niebla densa, a 80 m conservas cerca del 60 % de tu visibilidad; en un día despejado apenas cambia nada.
- **La lluvia también te oculta:** hasta un 30 % menos de detección a partir de 50 m con la lluvia más intensa, lleves el traje que lleves.
- **La experiencia cuenta:** un novato te nota a 0,85x y una leyenda a 1,2x.
- **Cada facción ve distinto:** Militares 1,3; Mercenarios / Monolito / Pecado 1,2; Deber / Libertad 1,1; Bandidos 0,95; Renegados 0,9; Ecologistas 0,85.
- Las luces juegan a favor y en contra:
  - Los NPC que vienen de una zona iluminada tardan en ver en la oscuridad (0,6x).
  - Tu linterna en la cara de un NPC a 25 m o menos lo deslumbra (0,55x) y lo pone en sospecha.
  - Los NPC que disparan un arma sin silenciador son 7 veces más visibles durante 0,2 s.
  - Cualquiera a menos de 7 m de una hoguera encendida se ve mejor.
  - Los trajes ghillie solo camuflan sobre terreno natural.
- Solo cuentan los NPC y monstruos hostiles: los aliados, los acompañantes y los neutrales nunca aparecen en el HUD, dan la alarma ni investigan tu ruido.
- La detección va a la misma velocidad con cualquier tasa de FPS.

**Sonido y ruido**
- Tus pasos se oyen hasta a 3 m agachado, 10 m andando, 20 m corriendo y 30 m esprintando. El radio crece con el peso y la respiración agitada (herido, agotado, sangrando), depende del `noise_k` del traje y baja con la lluvia. Los artefactos también lo cambian (gravi 1,2x, compass 0,75x).
- Solo las facciones hostiles reaccionan a tu ruido. Los sonidos suaves les despiertan curiosidad; los fuertes los alertan. Los objetos que sueltas hacen ruido al caer al suelo.
- Con AlifeTactics, las alertas por pasos se dejan a AT (sin alertas dobles) y el medidor de ruido muestra el radio que AT usa de verdad.
- Los mutantes huelen tu sangre: cuanto más sangras, desde más lejos te rastrean (hasta unos 60 m). También siguen tu rastro de sangre aunque hayas dejado de sangrar: corren si es fresco y se acercan sigilosamente al final, con su manada detrás. Perros y chupasangres tienen el mejor olfato, snorks y zombis el peor, las ratas lo ignoran. Cuando se acaba el olor, olfatean los alrededores un rato. La lluvia lo borra antes, el agua profunda lo corta y un mutante hambriento puede pararse a comer un cadáver reciente. Un mensaje y un gruñido te avisan cuando algo encuentra tu rastro.
- Sangre visible (Modded Exes): se forma un charco donde te quedas sangrando, y al pisar sangre dejas huellas sangrientas que los mutantes también huelen. Texturas de charcos y huellas de xcvb (*Blood pools with trails and steps*).

**Alarmas**
- Cuando un NPC te ve, sus compañeros de escuadra a menos de 200 m quedan alerta. Un monstruo que te ve alerta a los stalkers a menos de 150 m. Cada alarma se puede desactivar en el MCM.
- Sin conocimiento mágico de la escuadra: con AlifeTactics, un ataque que das sin ser visto solo te delata ante los NPC que te ven o ya combaten contigo.

**HUD**
- **Indicadores de amenaza:** un arco alrededor de la mira apunta a cada stalker o monstruo hostil que te está notando y se llena según sube su detección: blanco (te nota), ámbar (te busca o te persigue sin verte), rojo (te ve).
- **Panel de sigilo:** estado (OCULTO / SOSPECHA / BUSCANDO / DESCUBIERTO), un medidor de visibilidad y otro de ruido, con una marca que indica cuánto ruido puedes hacer antes de que te oiga el hostil más cercano.
- El medidor de detección se vacía más o menos medio segundo después de romper la línea de visión. El tamaño, la opacidad, la posición y la ocultación automática se ajustan en el MCM, y los indicadores tienen su propio tamaño y opacidad. Un aspecto desgastado lo integra con el juego; se puede desactivar para ver formas limpias. F8 muestra u oculta el medidor de ruido.

**Acciones de sigilo**
- **Muertes silenciosas con cuchillo** por la espalda (agachado, con cuchillo y sin ser detectado). Las misiones, el saqueo y las estadísticas las cuentan (compatible con *Stealth Kill Detection Fix*).
- **Esconder cadáveres:** agáchate junto a un cuerpo y mantén la tecla de ocultar (F6 por defecto) 3 s; un enemigo que te vea lo interrumpe. El cuerpo se queda y se puede saquear, pero los NPC lo ignoran hasta que uno pasa a su lado o lo ilumina con la linterna. Arrástralo antes a un sitio oscuro. Los cadáveres escondidos siguen así después de guardar y cargar.
- **Culpable de una muerte:** si un stalker neutral que investiga el cadáver de alguien de su facción te ve y lo mataste tú, su escuadra se vuelve hostil.
- **Treguas:** si una escuadra neutral se vuelve contra ti, por un cadáver o porque atacaste su campamento, guarda el arma y no te dejes ver. Los testigos se calman tras 30 segundos y una escuadra con heridos, tras 90. La que haya perdido a alguien por tu culpa no te perdona nunca, y cada escuadra perdona una sola vez.
- **Avisos por arma de todo el campamento:** cada NPC neutral cercano te pide que bajes el arma, no solo el líder de la escuadra, con una sola voz por hoguera. De cerca siguen apuntándote en lugar de darte la espalda.

**Visión nocturna de los NPC**
- Los stalkers de más rango pueden llevar gafas de visión nocturna (20 % los experimentados, hasta el 100 % las leyendas). De noche muestran un punto rojo en el ojo, apagan la linterna y ven mejor.

**Estabilidad y diagnóstico**
- Preparado para objetos destruidos, cambios de nivel y guardar/cargar; las configuraciones son parches DLTX, así que no provocan conflictos de archivos.
- Un log propio, `appdata/logs/stealth_overhaul.log`, registra cada detección con todos sus factores, además de las alarmas, las muertes silenciosas y datos de rendimiento. Viene desactivado: actívalo en el MCM para informar de un problema y adjúntalo junto con el log del motor.

**Casi todas las mecánicas se pueden desactivar en el MCM: una sección, 62 opciones, con niveles Fácil, Normal y Difícil.**

### Últimas actualizaciones

- **v5.45:** más opciones para el HUD y un sangrado que importa con *EFT Health System*. El medidor superior puede mostrar la detección en lugar de la luz, y los arcos de amenaza pueden indicar solo una dirección aproximada o desaparecer en combate. Con *EFT Health System*, sangrar ahora atrae a los mutantes y te hace más ruidoso (salvo con AlifeTactics). Un disparo con silenciador solo te delata ante el stalker al que aciertas, no ante toda su escuadra, y las linternas de arma de *Universal Tactical Light Framework* cuentan como tu linterna. Si una eliminación silenciosa falla porque el objetivo puede verte o está alerta, un mensaje te lo dice. La tecla para ocultar cuerpos ahora es F6 por defecto, porque en GAMMA la K también abre la ventana de habilidades. Si ya tenías el mod y el panel de sigilo no aparece en GAMMA, activa «Panel de sigilo» en el MCM. Arreglos de Expand: AlifeTactics se reconoce junto con *Arena Reforged* y el registro de diagnóstico ya no crece sin límite.
- **v5.44:** instalador, niveles de dificultad y noches más oscuras. El instalador adapta el mod a Anomaly o GAMMA y a tu mod de clima. Elige Fácil, Normal o Difícil, o activa Equilibrio personalizado para ajustar cada control (necesario si ya los habías cambiado). De noche los enemigos suelen tardar entre dos y tres veces más en verte, y la misma luz ya no te hace más visible que de día. Con lluvia intensa cuesta más verte, el camuflaje te oculta mejor de noche y el traje ghillie solo funciona en terreno natural. El medidor de detección refleja la detección real, y al desactivar la visión nocturna de los NPC también desaparecen los puntos de los ojos y vuelven a usar la linterna. Las escuadras neutrales ahora se vuelven hostiles si te ven al investigar a alguien que mataste, y los neutrales que pusiste en tu contra pueden calmarse si te retiras, salvo que hayas matado a uno de los suyos. Sin AlifeTactics, los stalkers ya no ignoran los objetos que sueltas. Sin Useful Idiots (incluido en GAMMA), los acompañantes en modo sigilo ahora combaten a los enemigos a menos de 30 m e ignoran a los más lejanos, salvo que estos ya estén luchando contra ti. Niveles y correcciones de detección de Expand.
- **v5.43.1:** reequilibrio de la detección. Los stalkers tranquilos tardan ahora 3,8 veces más en verte y los alertados 1,5 veces más, los alertados te pierden de vista antes cuando te cubres, y las armaduras media y pesada te delatan menos. Nuevos ajustes en el MCM para el tiempo de detección, el movimiento, el brillo nocturno y la visibilidad de las armaduras sustituyen a Luminosidad, Distancia y Velocidad. Diseñado por Expand.
- **v5.43:** HUD de sigilo más claro y menos alertas innecesarias de los NPC. El indicador rojo aparece solo mientras un enemigo puede verte; los que te persiguen sin contacto visual se muestran en ámbar. La detección débil (ajustable) y los enemigos que combaten contra otros objetivos ya no se muestran. Los sonidos de mutantes alertan a los NPC solo a menos de 30 m y durante 20 segundos (ajustable), y solo los mutantes hostiles activan la alarma. El registro viene desactivado por defecto. Desarrollada con Expand.
- **v5.42:** correcciones de una revisión del código: un rastro de sangre ya caducado no vuelve al cargar una partida, las botas manchadas ya no mantienen fresco un rastro antiguo (y vendado) mientras estás quieto, desactivar la ocultación de cadáveres ya no los deja ocultos para siempre, el medidor de detección baja a la velocidad correcta y el log conserva sus primeras líneas con *GAMMA Anti-Stutter*. Además: la linterna solo deslumbra a un NPC que te mire de frente a 25 m o menos, el HUD solo indica que te buscan ante peligros que vienen de ti (o de origen desconocido), una duración de alarma de 0 la desactiva y cada mutante espera 10 s entre alarmas.
- **v5.41:** los mutantes siguen tu rastro de sangre, aunque hayas dejado de sangrar, en manada y cada especie con su olfato (ajustable en el MCM); charcos y huellas de sangre; y se rehace la ocultación de cadáveres: se mantiene una tecla 3 s y los NPC aún pueden encontrar el cuerpo. El log de diagnóstico vuelve a funcionar con *GAMMA Anti-Stutter*, que lo silenciaba. Arreglos de Expand: alcance del olor a sangre, los NPC miran de dónde vino un ruido en vez de a ti a través de las paredes, el HUD sobrevive a los mods de reanimación, visión nocturna de los NPC.
- **v5.40:** se corrige un cierre del juego en `xr_danger.script` con AlifeTactics, y ese tipo de cierre queda prevenido en todos los scripts.
- **v5.39:** los guardias del búnker de los científicos cerca de Yanov vuelven a pelear contra los mutantes en lugar de dejarse atacar, y los indicadores de amenaza son más pequeños y transparentes, con aspecto desgastado (todo ajustable en el MCM).
- **v5.38:** el log explica las detecciones instantáneas (un NPC al que hieres sin ser visto te encuentra al momento).
- **v5.37:** ya no se cierra el juego al cargar una partida cuando el script de visión antiguo de otro mod gana en el orden de carga.
- **v5.36:** comprobación de compatibilidad con aviso en pantalla.
- **v5.35:** la niebla y la experiencia del NPC afectan a la visión.
- **v5.34:** solo los francotiradores y las armas con mira te detectan desde lejos.
- **v5.33:** revisión de la visión y el oído. Tu postura ya no cambia cómo se ven los NPC entre sí, un solo sonido ya no te vuelve a delatar al instante, los valores de Mercenarios y Libertad ya se aplican y el medidor de ruido coincide con AlifeTactics.

El changelog completo está en el README incluido con el mod.

---

## Русский

# Stealth Overhaul — Reworked

**Полная переработка стелса для STALKER Anomaly 1.5.2 / 1.5.3, совместима с GAMMA. Основана на классическом Stealth 2.0.1 от xcvb и переделывает его: кто вас видит и с какого расстояния, шум шагов, новый стелс-HUD, бесшумные убийства и сокрытие трупов.**

### Требования

- STALKER Anomaly 1.5.2 или 1.5.3 (GAMMA поддерживается).
- **Modded Exes** (обязательно).
- **MCM** (рекомендуется; без него используются значения по умолчанию).
- Необязательно, определяются автоматически: **AlifeTactics 1.3.0** и **xlibs 1.10.1**.

### Установка и несовместимые моды

1. Установите архив через MO2 и выберите игру (Anomaly или GAMMA), мод погоды (Atmospherics 2.69, Melancholy Weathers или другой), а также укажите, используете ли вы моды Alife от Damian Sirbu. Без MO2 скопируйте `gamedata` в папку Anomaly, а затем `gamedata` из каждой нужной папки внутри `options`.
2. **Отключите** эти моды:
   - *Stealth Overhaul - xcvb* (*45-* в GAMMA, включён по умолчанию). Этот мод его заменяет.
   - *G.A.M.M.A. Stealth Crash Fix*. Он заменил бы систему зрения этого мода.
   - *RE:DONE Combat AI v3.0* и любой другой мод, которому нужен «Stealth 2.31».
3. Поставьте этот мод **в самый низ списка MO2** (наивысший приоритет). Он должен быть выше по приоритету, чем:
   - *290- Atmospherics Shaders Weathers and Reshade*;
   - *NPC's can't see through foliage*;
   - *G.A.M.M.A. AI Rework*;
   - *Anti-Lag for GAMMA*, только старые версии (v0.58 не содержит файлов этого мода);
   - пакеты перевода *228-*, *287-* и *343-*.

Через несколько секунд после загрузки сохранения мод проверяет свои файлы. Если другой мод заменил один из них или оригинальный Stealth Overhaul всё ещё включён, сообщение на экране назовёт проблему и способ её исправить. Нет сообщения — всё в порядке.

### Возможности

**Кто вас видит и откуда**
- Скорость обнаружения зависит от освещения, дистанции, движения, переносимого веса, камуфляжа костюма и приседа. Ваша стойка, вес и костюм учитываются только тогда, когда NPC смотрит на вас, поэтому на бои между NPC они не влияют.
- Обычные NPC не могут заметить вас дальше **80 м**. **Снайперы на посту** и **NPC с оружием с прицелом** видят на все 160 м, а снайперы замечают вас в 1,3 раза быстрее. NPC, которые уже ищут вас, не ограничены.
- **Туман скрывает вас.** Эффект следует текущей погоде. В густом тумане на 80 м остаётся около 60 % заметности; в ясный день почти ничего не меняется.
- **Дождь тоже скрывает вас:** в самый сильный дождь на расстоянии от 50 м вас замечают до 30 % хуже, что бы вы ни носили.
- **Опыт важен:** новичок замечает вас с множителем 0,85, легенда — 1,2.
- **Фракции видят по-разному:** Военные 1,3; Наёмники / Монолит / Грех 1,2; Долг / Свобода 1,1; Бандиты 0,95; Ренегаты 0,9; Экологи 0,85.
- Свет работает и за вас, и против вас:
  - NPC, пришедшим из освещённого места, нужно время, чтобы видеть в темноте (0,6x).
  - Ваш фонарь, направленный в лицо NPC в пределах 25 м, ослепляет его (0,55x) и делает подозрительным.
  - NPC, стреляющие без глушителя, заметнее в 7 раз на 0,2 с.
  - Любой в пределах 7 м от горящего костра заметнее.
  - Костюмы «гилли» маскируют только на естественной поверхности.
- Учитываются только враждебные NPC и мутанты: союзники, спутники и нейтралы никогда не появляются на HUD, не поднимают тревогу и не проверяют ваш шум.
- Скорость обнаружения одинакова при любом FPS.

**Звук и шум**
- Шаги слышны до 3 м в приседе, 10 м шагом, 20 м бегом и 30 м спринтом. Радиус растёт с весом и тяжёлым дыханием (ранение, усталость, кровотечение), зависит от параметра костюма `noise_k` и уменьшается в дождь. Артефакты тоже его меняют (gravi 1,2x, compass 0,75x).
- На ваш шум реагируют только враждебные фракции. Тихие звуки вызывают любопытство, громкие — тревогу. Брошенные предметы шумят, когда падают на землю.
- С AlifeTactics тревога от шагов передаётся AT (без двойных тревог), а шкала шума показывает радиус, который действительно использует AT.
- Мутанты чуют вашу кровь: чем сильнее кровотечение, тем дальше они вас выслеживают (примерно до 60 м). Они также идут по вашему кровавому следу, даже когда кровотечение остановилось: бегут по свежему следу и подкрадываются вблизи, а за ними идёт стая. Лучший нюх у собак и кровососов, худший у снорков и зомби, крысы след не замечают. Когда запах кончается, мутанты какое-то время принюхиваются вокруг. Дождь смывает след быстрее, глубокая вода обрывает его, а голодный мутант может отвлечься на свежий труп. Сообщение и рычание предупреждают, что кто-то взял ваш след.
- Видимая кровь (Modded Exes): где вы стоите, истекая кровью, растёт лужа, а наступив в кровь, вы оставляете кровавые следы, которые мутанты тоже чуют. Текстуры луж и следов от xcvb (*Blood pools with trails and steps*).

**Тревога**
- Когда NPC замечает вас, его товарищи по группе в радиусе 200 м поднимают тревогу. Мутант, заметивший вас, поднимает тревогу у сталкеров в радиусе 150 м. Каждую тревогу можно отключить в MCM.
- Без «магического» знания группы: с AlifeTactics незамеченная атака раскрывает вас только тем NPC, которые вас видят или уже с вами сражаются.

**HUD**
- **Индикаторы угрозы:** дуга вокруг прицела указывает на каждого враждебного сталкера или мутанта, который вас замечает, и заполняется по мере роста обнаружения: белая (замечает), жёлтая (ищет или преследует, не видя вас), красная (видит вас).
- **Стелс-панель:** статус (СКРЫТ / ПОДОЗРЕНИЕ / ПОИСК / ОБНАРУЖЕН), шкалы заметности и шума с меткой, показывающей, насколько громко можно двигаться, пока ближайший враг вас не услышит.
- Шкала обнаружения обнуляется примерно через полсекунды после того, как вы прервали прямую видимость. Размер, прозрачность, положение и автоскрытие настраиваются в MCM, а у индикаторов есть свои размер и прозрачность. Потёртый вид вписывает HUD в игру; его можно выключить и вернуть чистые формы. F8 показывает или скрывает шкалу шума.

**Стелс-действия**
- **Бесшумные убийства ножом** со спины (присед, нож, вас не заметили). Квесты, лут и статистика их учитывают (совместимо со *Stealth Kill Detection Fix*).
- **Сокрытие трупов:** присядьте рядом с телом и удерживайте клавишу укрытия (по умолчанию F6) 3 с; враг, который вас видит, прерывает это. Тело остаётся на месте, его можно обыскать, но NPC не замечают его, пока кто-нибудь не подойдёт вплотную или не осветит его фонарём. Сначала оттащите его в тёмное место. Спрятанные трупы остаются спрятанными после сохранения и загрузки.
- **Обвинение в убийстве:** если нейтральный сталкер, осматривающий тело товарища по группировке, увидит вас, а убили его вы, его отряд станет враждебным.
- **Перемирие:** если нейтральный отряд стал враждебным из-за тела или нападения на его лагерь, уберите оружие и не попадайтесь ему на глаза. Свидетели успокоятся через 30 секунд, отряд с ранеными — через 90. Отряд, потерявший бойца по вашей вине, не простит никогда, и каждый отряд прощает только один раз.
- **Предупреждения всего лагеря:** каждый нейтральный NPC рядом просит вас убрать оружие, а не только командир группы, причём у костра говорит один голос. Вблизи они продолжают целиться в вас, а не отворачиваются.

**Ночное зрение NPC**
- Сталкеры высокого ранга могут иметь ПНВ (20 % у опытных, до 100 % у легенд). Ночью у них видна красная точка на глазу, они выключают фонарь и видят лучше.

**Стабильность и диагностика**
- Устойчив к уничтоженным объектам, смене локаций и сохранению/загрузке; конфиги — это DLTX-патчи, поэтому конфликтов файлов нет.
- Отдельный лог `appdata/logs/stealth_overhaul.log` записывает каждое обнаружение со всеми его факторами, а также тревоги, бесшумные убийства и данные о производительности. По умолчанию он выключен: включите его в MCM, чтобы сообщить о проблеме, и приложите вместе с логом движка.

**Почти каждую механику можно отключить в MCM: одна секция, 62 опции и пресеты «Лёгкий», «Обычный» и «Сложный».**

### Последние обновления

- **v5.45:** новые настройки HUD и кровотечение, которое имеет значение с *EFT Health System*. Верхний индикатор может показывать обнаружение вместо освещённости, а дуги угроз — указывать лишь примерное направление или исчезать в бою. С *EFT Health System* кровотечение теперь привлекает мутантов и делает вас шумнее (кроме игры с AlifeTactics). Выстрел с глушителем выдаёт вас только тому сталкеру, в которого вы попали, а не всему его отряду, а фонари на оружии из *Universal Tactical Light Framework* считаются вашим фонариком. Если бесшумное устранение не удалось, потому что цель может вас видеть или настороже, об этом сообщит подсказка. Клавиша укрытия тел по умолчанию теперь F6, потому что в GAMMA клавиша K также открывает окно навыков. Если мод уже был установлен и в GAMMA не видно панели, включите «Панель скрытности» в MCM. Исправления от Expand: AlifeTactics распознаётся вместе с *Arena Reforged*, а журнал диагностики больше не растёт без ограничений.
- **v5.44:** установщик, уровни сложности и более тёмные ночи. Установщик настраивает мод под Anomaly или GAMMA и под ваш мод погоды. Выберите «Лёгкий», «Обычный» или «Сложный» либо включите «Свою настройку баланса», чтобы настроить каждый ползунок (это нужно, если вы уже меняли их). Ночью врагам обычно требуется в два-три раза больше времени, чтобы вас заметить, и при одинаковом свете вы больше не заметнее, чем днём. В сильный дождь вас труднее заметить, камуфляж лучше скрывает ночью, а костюм «гилли» работает только на естественной поверхности. Шкала обнаружения отражает реальное обнаружение, а отключение ПНВ у NPC убирает и точки у глаз и возвращает налобные фонари. Нейтральные отряды теперь становятся враждебными, если видят вас, найдя убитого вами товарища, а настроенные вами против себя нейтралы могут успокоиться, если вы отступите и никого из них не убили. Без AlifeTactics сталкеры больше не игнорируют брошенные вами предметы. Без Useful Idiots (входит в GAMMA) спутники в режиме скрытности теперь сражаются с врагами ближе 30 м и не трогают дальних, если только те уже не сражаются с вами. Уровни сложности и исправления обнаружения — Expand.
- **v5.43.1:** новый баланс обнаружения. Спокойным сталкерам теперь нужно в 3,8 раза больше времени, чтобы вас заметить, встревоженным — в 1,5 раза больше; встревоженные сталкеры быстрее теряют вас из виду, когда вы уходите в укрытие, а средняя и тяжёлая броня меньше вас выдаёт. Новые настройки MCM для времени обнаружения, движения, яркости ночи и заметности брони заменяют «Освещенность», «Дистанцию» и «Скорость». Автор баланса — Expand.
- **v5.43:** более понятный HUD скрытности и меньше лишних тревог NPC. Красный индикатор появляется, только пока враг вас видит; преследующие без визуального контакта отмечаются жёлтым. Слабое обнаружение (настраивается) и враги, занятые боем с другими целями, больше не отображаются. Звуки мутантов тревожат NPC только в пределах 30 м и на 20 секунд (настраивается), а тревогу поднимают только враждебные мутанты. Ведение лога по умолчанию отключено. Разработано совместно с Expand.
- **v5.42:** исправления по итогам проверки кода: истёкший кровавый след больше не возвращается при загрузке сохранения, окровавленные ботинки больше не поддерживают старый (перевязанный) след свежим, пока вы стоите на месте, отключение скрытия тел больше не оставляет их скрытыми навсегда, шкала обнаружения спадает с правильной скоростью, а журнал сохраняет первые строки с *GAMMA Anti-Stutter*. Кроме того: фонарь ослепляет NPC, только если тот смотрит на вас в пределах 25 м, HUD показывает поиск только при опасности, исходящей от вас (или неизвестного происхождения), длительность тревоги 0 отключает её, а каждый мутант выжидает 10 с между тревогами.
- **v5.41:** мутанты идут по вашему кровавому следу, даже когда кровотечение остановилось, стаями и у каждого вида свой нюх (настраивается в MCM); лужи и следы крови; а сокрытие трупов переделано: нужно удерживать клавишу 3 с, и NPC всё ещё могут найти спрятанное тело. Журнал диагностики снова работает с *GAMMA Anti-Stutter*, который его отключал. Исправления от Expand: дальность запаха крови, NPC смотрят туда, откуда донёсся шум, а не на вас сквозь стены, HUD не пропадает с модами воскрешения, ночное зрение NPC.
- **v5.40:** исправлен вылет в `xr_danger.script` при AlifeTactics; такой же вылет теперь предотвращён во всех скриптах.
- **v5.39:** охрана бункера учёных возле Янова снова сражается с мутантами, а не позволяет им нападать, а индикаторы угрозы стали меньше и прозрачнее, с потёртым видом (всё настраивается в MCM).
- **v5.38:** лог объясняет мгновенные обнаружения (NPC, которого вы ранили незамеченным, сразу находит вас).
- **v5.37:** игра больше не вылетает при загрузке сохранения, если в порядке загрузки побеждает старый скрипт зрения из другого мода.
- **v5.36:** проверка совместимости с сообщением на экране.
- **v5.35:** туман и опыт NPC влияют на зрение.
- **v5.34:** издалека вас замечают только снайперы и оружие с прицелом.
- **v5.33:** пересмотр зрения и слуха. Ваша стойка больше не влияет на то, как NPC видят друг друга, один звук больше не раскрывает вас мгновенно, значения для Наёмников и Свободы теперь применяются, а шкала шума совпадает с AlifeTactics.

Полный список изменений — в README, который входит в мод.
