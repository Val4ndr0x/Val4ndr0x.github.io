<script setup>
import { guiaPorSlug } from "~/data/creador";

// Guía: Tu perfil frente a +50.000 personas (método del reel ganador)
// La URL sale del nombre del archivo: /guias/instagram-50k
// El PDF descargable está en public/guias/instagram-50k.pdf.
const guia = guiaPorSlug("instagram-50k");
const mascota = (pose) => `/imagenes/automata/mascota-${pose}.webp`;

useHead({
  title: `${guia.titulo} · Guías · Val4ndr0x`,
  meta: [{ name: "description", content: guia.descripcion }],
});

const indice = [
  { titulo: "Por qué funciona", nota: "cómo reparte Instagram tus reels" },
  { titulo: "Encuentra el reel ganador", nota: "pasos 1 y 2" },
  { titulo: "Desármalo con IA", nota: "pasos 3 y 4" },
  { titulo: "Antes de publicar", nota: "checklist y resumen" },
];

const senales = [
  { titulo: "Tiempo de visualización", texto: "Cuánta gente se queda después de los primeros segundos y cuánta lo ve entero. El gancho decide casi todo." },
  { titulo: "Envíos por mensaje", texto: "Que alguien mande tu reel a un amigo es de las señales más fuertes de que el contenido vale la pena." },
  { titulo: "Guardados y comentarios", texto: "Un reel útil se guarda para después. Una pregunta al final invita a comentar." },
  { titulo: "Seguidores (no tanto)", texto: "No hace falta tener muchos. Un buen reel en una cuenta chica le gana a un reel flojo en una cuenta famosa." },
];

const busquedas = `ropa deportiva → «rutina en casa» · «bajar de peso» · «abdomen plano»
cafetería      → «café en casa» · «desayuno rápido» · «receta de latte»
inmobiliaria   → «comprar primera casa» · «ahorrar para la entrada»
tecnología     → «trucos del celular» · «wifi lento» · «ChatGPT trucos»`;

const eleccion = [
  { titulo: "Que sí", texto: "Un formato que puedas hacer tú (hablando a cámara, en pantalla, con texto…). Mejor si es de una cuenta más pequeña que sus vistas: ahí ganó el contenido, no la fama." },
  { titulo: "Que no", texto: "Vídeos que funcionaron por una celebridad, un baile de moda o un presupuesto que no tienes. Esa estructura no te sirve." },
];

const grabar = [
  { titulo: "iPhone", texto: "Abre el Centro de control (desliza desde arriba a la derecha), toca Grabar pantalla, reproduce el reel entero y para la grabación." },
  { titulo: "Android", texto: "Desliza dos veces desde arriba, toca Grabar pantalla y elige grabar el audio del dispositivo. Reproduce el reel entero y para." },
];

const promptAnalisis = `Este reel tiene más de un millón de vistas. Analízalo como un editor de vídeo:
1. El gancho: qué pasa en los 3 primeros segundos y por qué detiene el scroll.
2. El ritmo: cada cuántos segundos cambia algo (plano, texto, idea).
3. La duración y cómo se reparte (gancho, desarrollo, cierre).
4. El cierre: cómo termina y qué le pide al que lo ve.
5. Por qué crees que la gente lo comparte.
Devuélvemelo como una plantilla con huecos que yo pueda rellenar.`;

const promptGuion = `Usa esa misma estructura para escribir un guion nuevo sobre [tu tema] para [tu cliente: quién es y qué problema tiene]. Que dure unos [30] segundos, con el gancho en la primera frase, frases cortas para decir a cámara y una pregunta al final para que comenten. Dame también 3 ganchos alternativos y el texto para poner en pantalla.`;

const promptsExtra = `Dame 10 ideas de reels sobre [tu nicho] que encajen en esta misma estructura.

Hazme 5 ganchos más cortos y directos. Ninguno puede empezar con «Hola» ni con «En este vídeo».

Escribe la descripción del reel en 3 líneas, con una pregunta para comentar y 5 hashtags de [tu nicho].`;

const checklist = [
  { titulo: "Gancho en 1 frase", texto: "Lo importante en el primer segundo: una pregunta, un número o una promesa clara." },
  { titulo: "Texto en pantalla", texto: "Mucha gente lo ve sin sonido. El titular debe entenderse solo." },
  { titulo: "Vertical 9:16", texto: "Pantalla completa, nada importante en los bordes ni abajo." },
  { titulo: "Sin relleno", texto: "Corta silencios y saludos. Si una frase no suma, fuera." },
  { titulo: "Pregunta al final", texto: "Algo fácil de contestar en una palabra para que comenten." },
  { titulo: "Mide y repite", texto: "A las 48 h mira las Estadísticas. Lo que funcionó, repítelo con otro tema." },
];

const cierre = `1. Buscar: lupa → tema de tu nicho o problema de tu cliente → pestaña Reels
2. Elegir: un reel de +1 millón de vistas que tú podrías grabar
3. Grabar: grabación de pantalla del celular, del principio al final
4. Analizar: ChatGPT + prompt de análisis + prompt de tu guion`;
</script>

<template>
  <MarcoGuias>
    <article class="guia-doc" :style="{ '--g-tono': guia.tono }">
      <a href="/guias" class="guia-volver solo-pantalla"><IconoLinea nombre="flecha" />Todas las guías</a>

      <GuiaPortada
        etiqueta="Guía completa · Instagram"
        titulo="Tu perfil frente a"
        destacado="+50.000 personas"
        resumen="El método del reel: busca un reel que ya pasó el millón de vistas, deja que la IA te desarme su <strong>estructura</strong> y úsala en <strong>tu propio tema</strong>. Sin pagar publicidad."
        :chips="['4 pasos', 'Prompts incluidos', 'Nivel básico']"
        :indice="indice"
        :mascota="mascota('explica')"
      />

      <!-- 01 -->
      <GuiaPaso
        :numero="1"
        etiqueta="Por qué funciona"
        titulo="Instagram enseña tus reels a"
        destacado="quien no te sigue"
        intro="Cada reel se prueba primero con un grupo pequeño de gente. Si esa gente lo mira hasta el final, lo comparte o lo guarda, Instagram se lo enseña a un grupo más grande. Y otro. Así es como una cuenta chica llega a miles de personas."
      >
        <div class="guia-rejilla">
          <GuiaTarjeta
            v-for="(s, n) in senales"
            :key="s.titulo"
            :titulo="s.titulo"
            :color="`var(--g-c${(n % 4) + 1})`"
          >
            {{ s.texto }}
          </GuiaTarjeta>
        </div>

        <GuiaNota titulo="La idea del método:" :mascota="mascota('idea')">
          si un formato ya enganchó a más de un millón de personas, su <strong>estructura</strong> (cómo empieza, el ritmo, cuánto dura, cómo cierra) está probada. Tú no copias el vídeo: copias el esqueleto y le pones tu tema.
        </GuiaNota>
        <GuiaNota titulo="Dónde mirarlo:" :mascota="mascota('laptop')">
          pasa tu perfil a <strong>cuenta profesional</strong> (creador o empresa). Así ves en <strong>Estadísticas</strong> cuántas cuentas que no te siguen vieron cada reel.
        </GuiaNota>
      </GuiaPaso>

      <!-- 02 -->
      <GuiaPaso
        :numero="2"
        etiqueta="Encuentra el reel ganador"
        titulo="Busca tu nicho y quédate"
        destacado="con uno de +1 millón"
        intro="En la lupa de Instagram escribe un tema de tu nicho o el <strong>problema de tu cliente</strong> (no tu producto). Luego toca la pestaña <strong>Reels</strong> para ver solo vídeos."
      >
        <GuiaCodigo etiqueta="Ejemplos de búsqueda" :codigo="busquedas" />

        <h3 class="guia-subtitulo">Elige uno que pase el millón de vistas</h3>
        <p>Mira el contador de reproducciones. Las vistas son la prueba de que el tema ya interesa. Elige uno que se parezca a lo que tú podrías grabar.</p>
        <div class="guia-rejilla">
          <GuiaTarjeta
            v-for="(e, n) in eleccion"
            :key="e.titulo"
            :titulo="e.titulo"
            :color="n === 0 ? 'var(--g-c4)' : 'var(--g-c2)'"
          >
            {{ e.texto }}
          </GuiaTarjeta>
        </div>

        <GuiaNota titulo="Haz una lista de 3 a 5:" :mascota="mascota('pensando')">
          guarda los candidatos en una colección (icono de guardar). Si varios comparten el mismo tipo de gancho, ya sabes qué funciona en tu nicho.
        </GuiaNota>
      </GuiaPaso>

      <!-- 03 -->
      <GuiaPaso
        :numero="3"
        etiqueta="Desármalo con IA"
        titulo="Grábalo y"
        destacado="súbelo a ChatGPT"
        intro="La grabación de pantalla viene incluida en el celular: no necesitas ninguna app. Luego ChatGPT te analiza el vídeo y te escribe un guion nuevo con la misma estructura."
      >
        <div class="guia-rejilla">
          <GuiaTarjeta
            v-for="(g, n) in grabar"
            :key="g.titulo"
            :titulo="g.titulo"
            :color="`var(--g-c${n + 1})`"
          >
            {{ g.texto }}
          </GuiaTarjeta>
        </div>
        <p>¿No ves el botón? En iPhone añádelo en <strong>Ajustes → Centro de control</strong>; en Android, edita los ajustes rápidos con el lápiz.</p>

        <h3 class="guia-subtitulo">Prompt 1 · el análisis</h3>
        <p>Abre ChatGPT, toca el <strong>+</strong>, adjunta la grabación y pega esto:</p>
        <GuiaCodigo etiqueta="Prompt · Adjunta el vídeo y pega esto" tipo="prompt" :codigo="promptAnalisis" />

        <h3 class="guia-subtitulo">Prompt 2 · tu guion</h3>
        <p>En el mismo chat, cambia lo que va entre corchetes:</p>
        <GuiaCodigo etiqueta="Prompt · En el mismo chat" tipo="prompt" :codigo="promptGuion" />

        <h3 class="guia-subtitulo">Prompts extra</h3>
        <GuiaCodigo etiqueta="Prompts · Para seguir en el mismo chat" tipo="prompt" :codigo="promptsExtra" />

        <GuiaNota titulo="¿No acepta el vídeo?" :mascota="mascota('teclea')">
          sube 4 o 5 <strong>capturas</strong> (el primer segundo, la mitad y el final) y escribe lo que dice la voz. También puedes usar Gemini, que lee vídeos completos.
        </GuiaNota>
        <GuiaNota titulo="Copia la estructura, no el vídeo:" :mascota="mascota('senala')">
          no resubas el reel de otra persona ni uses su texto tal cual. Graba el tuyo, con tu tema y tus palabras. La grabación es solo para analizarla.
        </GuiaNota>
      </GuiaPaso>

      <!-- 04 -->
      <GuiaPaso
        :numero="4"
        etiqueta="Antes de publicar"
        titulo="Checklist del"
        destacado="reel que engancha"
        intro="Repasa esto antes de darle a publicar."
      >
        <div class="guia-rejilla">
          <GuiaTarjeta
            v-for="(c, n) in checklist"
            :key="c.titulo"
            :titulo="c.titulo"
            suave
            :color="`var(--g-c${(n % 4) + 1})`"
          >
            {{ c.texto }}
          </GuiaTarjeta>
        </div>
      </GuiaPaso>

      <GuiaDescarga
        titulo="Tu próximo reel,"
        destacado="hoy."
        texto="Haz los 4 pasos con un solo reel y graba el tuyo esta semana. Cuéntame en comentarios qué tema elegiste y cuántas vistas sacó."
        :archivo="guia.archivo"
        :mascota="mascota('celebra')"
      >
        <GuiaCodigo etiqueta="Resumen" :codigo="cierre" />
        <p class="guia-firma">Más trucos de tecnología en → <strong>@automata.ofi</strong></p>
      </GuiaDescarga>

      <GuiaAutor />
    </article>
  </MarcoGuias>
</template>
