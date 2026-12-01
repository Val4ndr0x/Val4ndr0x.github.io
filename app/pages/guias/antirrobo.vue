<script setup>
import { guiaPorSlug } from "~/data/creador";

// Guía: Si te roban el celular, que no le sirva al ladrón (reel del IMEI)
// La URL sale del nombre del archivo: /guias/antirrobo
// El PDF descargable está en public/guias/antirrobo.pdf.
const guia = guiaPorSlug("antirrobo");
const mascota = (pose) => `/imagenes/automata/mascota-${pose}.webp`;

useHead({
  title: `${guia.titulo} · Guías · Val4ndr0x`,
  meta: [{ name: "description", content: guia.descripcion }],
});

const indice = [
  { titulo: "Guarda tu IMEI", nota: "*#06# y dónde dejarlo" },
  { titulo: "Lo que tu celular ya trae", nota: "actívalo hoy" },
  { titulo: "La app antirrobo", nota: "Hammer Security (Android)" },
  { titulo: "Si te lo roban", nota: "qué hacer y en qué orden" },
  { titulo: "Lista final", nota: "repásala en 5 minutos" },
];

const imei = [
  { titulo: "Otra forma de verlo", texto: "Android: Ajustes › Acerca del teléfono. iPhone: Ajustes › General › Información. También viene en la caja y en la factura." },
  { titulo: "¿Te salen dos?", texto: "Si tu celular es de dos chips (Dual SIM) tendrás IMEI 1 e IMEI 2. Guarda los dos." },
  { titulo: "Dónde guardarlo", texto: "Haz una captura y envíatela a tu correo y a una persona de confianza. Así lo tienes aunque pierdas el celular." },
  { titulo: "No lo publiques", texto: "Es un dato tuyo. No lo subas a redes ni lo mandes a desconocidos." },
];

const funciones = [
  { titulo: "Ubicación en el mapa", texto: "Ves dónde está tu celular y la envía a tus contactos de emergencia." },
  { titulo: "Foto al intruso", texto: "Si alguien intenta desbloquearlo con una clave equivocada, le saca una foto con la cámara frontal." },
  { titulo: "Apagado falso", texto: "Si el ladrón lo intenta apagar, la app finge que se apaga mientras sigue enviando la ubicación." },
  { titulo: "Alarma a distancia", texto: "Desde su web puedes hacerlo sonar, mostrar un mensaje o pedir fotos." },
];

const robo = [
  { titulo: "1 · Localiza y bloquea", texto: "Desde Find Hub, Buscar o la web de Hammer: márcalo como perdido y bloquéalo. No lo borres todavía: si lo borras, dejas de poder localizarlo." },
  { titulo: "2 · Llama a tu operador", texto: "Con tu IMEI y tu documento a mano, pide suspender tu línea y reportar el IMEI por robo. En muchos países el reporte se comparte entre compañías y el celular deja de funcionar con cualquier chip." },
  { titulo: "3 · Cambia tus contraseñas", texto: "Cuenta de Google o Apple, correo, banco y redes. Activa la verificación en dos pasos en WhatsApp y avisa a tus contactos por si alguien se hace pasar por ti." },
  { titulo: "4 · Pon la denuncia", texto: "Con el IMEI incluido. Te la pueden pedir el operador o el seguro, y sirve si la policía recupera el aparato." },
];

const checklist = [
  "Marqué *#06# y guardé mi IMEI (los dos si es Dual SIM)",
  "Me lo envié al correo y a una persona de confianza",
  "Tengo bloqueo de pantalla con un PIN difícil",
  "Find Hub (Android) o Buscar (iPhone) está activado",
  "Activé la protección antirrobo / del dispositivo robado",
  "Instalé Hammer Security desde Google Play y la probé (Android)",
  "Sé el número de mi operador para llamar si me lo roban",
  "Compartí esta guía con mi familia",
];

const cierre = `1. Hoy: marca *#06# y guarda tu IMEI fuera del celular
2. Activa Find Hub (Android) o Buscar (iPhone) y el bloqueo de pantalla
3. Android: instala Hammer Security desde Google Play y pruébala
4. Si te lo roban: localiza y bloquea → operador → contraseñas → denuncia`;
</script>

<template>
  <MarcoGuias>
    <article class="guia-doc" :style="{ '--g-tono': guia.tono }">
      <a href="/guias" class="guia-volver solo-pantalla"><IconoLinea nombre="flecha" />Todas las guías</a>

      <GuiaPortada
        etiqueta="Guía antirrobo · Celular"
        titulo="Si te roban el celular,"
        destacado="que no le sirva al ladrón"
        resumen="El paso a paso del reel: guarda tu <strong>IMEI</strong>, sabe qué hacer en los primeros minutos y deja tu celular preparado para <strong>localizarlo, fotografiar al intruso y hacerlo sonar</strong> a distancia."
        :chips="['5 pasos', 'Android y iPhone', 'Nivel básico']"
        :indice="indice"
        :mascota="mascota('senala')"
      />

      <!-- 01 -->
      <GuiaPaso
        :numero="1"
        etiqueta="Guarda tu IMEI"
        titulo="El número que"
        destacado="el ladrón no quiere que tengas"
        intro="El IMEI es como el DNI de tu celular: un número de 15 cifras que identifica ese aparato y ningún otro. Con él, tu compañía puede bloquear el teléfono para que no funcione con ningún chip."
      >
        <GuiaCodigo etiqueta="Ábrelo en el teclado de llamadas y márcalo" :codigo="'*#06#'" />

        <div class="guia-rejilla">
          <GuiaTarjeta
            v-for="(c, n) in imei"
            :key="c.titulo"
            :titulo="c.titulo"
            :color="`var(--g-c${(n % 4) + 1})`"
          >
            {{ c.texto }}
          </GuiaTarjeta>
        </div>

        <GuiaNota titulo="Hazlo ahora, no mañana:" :mascota="mascota('idea')">
          son 30 segundos. Cuando te roban el celular ya no puedes marcar *#06#, y la caja casi nunca aparece cuando la buscas.
        </GuiaNota>
      </GuiaPaso>

      <!-- 02 -->
      <GuiaPaso
        :numero="2"
        etiqueta="Lo que tu celular ya trae"
        titulo="Actívalo"
        destacado="antes de que pase"
        intro="Android y iPhone tienen localizador y bloqueo propios. Solo funcionan si los activas <strong>antes</strong> del robo. Los nombres cambian un poco según la marca y la versión: si no encuentras una opción, escribe la palabra clave en el buscador de Ajustes."
      >
        <h3 class="guia-subtitulo">Android · Google Find Hub (antes «Encontrar mi dispositivo»)</h3>
        <ul>
          <li><strong>Localizar, hacer sonar y bloquear:</strong> se activa al iniciar sesión con tu cuenta de Google. Compruébalo buscando <strong>«Find Hub»</strong> o <strong>«Encontrar»</strong> en Ajustes.</li>
          <li><strong>Protección antirrobo:</strong> activa <strong>Bloqueo por detección de robo</strong> (bloquea la pantalla si alguien te lo arranca y sale corriendo), <strong>Bloqueo sin conexión</strong> y <strong>Bloqueo remoto</strong>.</li>
        </ul>
        <GuiaCodigo etiqueta="Ruta en Android" :codigo="'Ajustes › Google › Todos los servicios › Protección antirrobo'" />

        <h3 class="guia-subtitulo">iPhone · Buscar (Find My)</h3>
        <ul>
          <li><strong>Buscar mi iPhone:</strong> actívalo. Con él ves dónde está, lo haces sonar y lo marcas como perdido.</li>
          <li><strong>Enviar última ubicación:</strong> manda la ubicación a Apple justo antes de que se quede sin batería.</li>
          <li><strong>Protección del dispositivo robado:</strong> pide Face ID para cambios importantes cuando estás lejos de casa. Búscala escribiendo <strong>«robado»</strong> en Ajustes.</li>
        </ul>
        <GuiaCodigo etiqueta="Ruta en iPhone" :codigo="'Ajustes › [tu nombre] › Buscar › Buscar mi iPhone'" />

        <GuiaNota titulo="Bloqueo de pantalla obligatorio:" :mascota="mascota('pensando')">
          sin PIN, patrón o huella, ninguna de estas protecciones sirve de mucho. Evita PIN fáciles como 1234 o tu fecha de nacimiento.
        </GuiaNota>
      </GuiaPaso>

      <!-- 03 -->
      <GuiaPaso
        :numero="3"
        etiqueta="La app antirrobo"
        titulo="Hammer Security"
        destacado="(Android)"
        intro="Es la app de las funciones del reel. Está en Google Play y suma lo que Android no trae de serie. Tiene una versión con anuncios y una suscripción con más funciones; revisa en la propia app qué incluye cada una."
      >
        <div class="guia-rejilla">
          <GuiaTarjeta
            v-for="(f, n) in funciones"
            :key="f.titulo"
            :titulo="f.titulo"
            :color="`var(--g-c${(n % 4) + 1})`"
          >
            {{ f.texto }}
          </GuiaTarjeta>
        </div>

        <div class="guia-rutina">
          <img :src="mascota('teclea')" alt="" class="guia-mascota" loading="lazy" decoding="async" />
          <div>
            <h3 class="guia-subtitulo">Cómo dejarla lista (10 minutos, una sola vez)</h3>
            <ol>
              <li>Instálala <strong>solo desde Google Play</strong>. Nunca desde un APK «modificado» de otra web.</li>
              <li>Concede los permisos que pide (ubicación, cámara, administrador del dispositivo). Sin ellos no puede proteger el celular.</li>
              <li>Añade <strong>2 o 3 contactos de emergencia</strong> de confianza.</li>
              <li>Activa la <strong>foto al intruso</strong> y el <strong>apagado falso</strong>.</li>
              <li><strong>Pruébala:</strong> mete mal tu PIN a propósito y comprueba que te llega la foto.</li>
            </ol>
          </div>
        </div>

        <GuiaNota titulo="¿Tienes iPhone?" :mascota="mascota('laptop')">
          Hammer Security no está para iOS. Usa <strong>Buscar</strong> con las tres opciones del paso anterior: es lo más completo que permite Apple.
        </GuiaNota>
      </GuiaPaso>

      <!-- 04 -->
      <GuiaPaso
        :numero="4"
        etiqueta="Si te lo roban"
        titulo="Qué hacer"
        destacado="y en qué orden"
        intro="Con el susto es fácil saltarse pasos. Hazlos desde otro celular o un ordenador, en este orden."
      >
        <div class="guia-rejilla">
          <GuiaTarjeta
            v-for="(r, n) in robo"
            :key="r.titulo"
            :titulo="r.titulo"
            :color="`var(--g-c${(n % 4) + 1})`"
          >
            {{ r.texto }}
          </GuiaTarjeta>
        </div>

        <GuiaNota titulo="No vayas tú a buscarlo:" :mascota="mascota('senala')">
          si el mapa te dice dónde está, pásale la ubicación a la policía. Ningún celular vale más que tu seguridad.
        </GuiaNota>
      </GuiaPaso>

      <!-- 05 -->
      <GuiaPaso
        :numero="5"
        etiqueta="Lista final"
        titulo="Tu celular,"
        destacado="al 100 %"
        intro="Marca cada casilla. Si las tienes todas, para el ladrón tu celular es un ladrillo."
      >
        <ul>
          <li v-for="c in checklist" :key="c">☐ {{ c }}</li>
        </ul>
      </GuiaPaso>

      <GuiaDescarga
        titulo="Hazlo hoy,"
        destacado="no mañana."
        texto="Mándasela al grupo de tu familia: los que más lo necesitan son los que menos se enteran. Y cuéntame en comentarios: ¿ya tenías guardado tu IMEI?"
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
