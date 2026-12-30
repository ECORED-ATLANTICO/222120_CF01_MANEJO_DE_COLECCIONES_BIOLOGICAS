<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5.overflow-hidden
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span 2
      h1 Sistema de información geográfica y georreferenciación	

    .row.justify-content-center.align-items-center.mb-3
      .col-6.col-lg-3.mb-4.mb-lg-0
        figure
          img(src="@/assets/curso/tema2/img_1.png", class="img-fluid")
      .col-12.col-lg-9
        p.mb-4(data-aos="fade-right") La información geográfica constituye uno de los componentes fundamentales de la documentación de especímenes biológicos. La localización espacial permite relacionar la presencia de una especie con un territorio determinado y analizar patrones de distribución, diversidad, hábitat y cambios ambientales.
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-0(data-aos="fade-right") 
          p.mb-0 El manual de métodos para inventarios de biodiversidad desarrolla un componente específico sobre coordenadas geográficas y documentación de los sitios de observación y muestreo. El documento incluye contenidos sobre coordenadas geográficas, sistemas de coordenadas y estimación de coordenadas a partir de cartografía (Villarreal <em>et al.</em>, 2004).

    Separador

    #t_2_1.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 2.1 Concepto
    .mb-0

    .bloque-texto-g.color-acento-contenido.p-3.p-sm-4.p-md-5.mb-3(data-aos="zoom-in-right")
      .bloque-texto-g__img(
        :style="{'background-image': `url(${require('@/assets/curso/tema2/img_2.png')})`}"
        role="img"
      )
      .bloque-texto-g__texto.p-4
        p.mb-0 Un Sistema de Información Geográfica (SIG) puede entenderse como un conjunto de herramientas y procedimientos destinados a capturar, almacenar, organizar, consultar, analizar y representar información vinculada con una posición geográfica. En el estudio de la biodiversidad, permite localizar sitios de muestreo, registrar la distribución de especies, reconocer las condiciones ambientales y planificar actividades de recolección de especímenes biológicos. Además, contribuye a organizar la información obtenida durante el trabajo de campo y a respaldar la toma de decisiones en procesos de investigación y conservación.

    Separador

    #t_2_2.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 2.2 Componente
    .mb-0

    .row.justify-content-center.align-items-center.mb-5
      .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
        figure
          img(src="@/assets/curso/tema2/img_3.png", class="img-fluid")
      .col-12.col-lg-11.mb-0(data-aos="fade-right")
        p.mb-0 Para comprender cómo se organiza y utiliza la información en un Sistema de Información Geográfica, es importante reconocer los componentes que permiten relacionar las características del territorio con los datos obtenidos durante las actividades de campo

    .row.justify-content-center.align-items-stretch.mb-5
      .col-12.col-lg-9.order-2.order-lg-1.mb-0
        AcordionA.mb-0(tipo="b" clase-tarjeta="tarjeta color-secundario-vc")
          div(titulo="Información espacial")
            p.mb-0 Corresponde a los datos que permiten identificar la ubicación, la forma, el tamaño y la distribución de los elementos sobre la superficie terrestre. Se representa mediante coordenadas geográficas y elementos cartográficos, como puntos, líneas y polígonos, que facilitan la elaboración de mapas y el análisis de las relaciones entre diferentes lugares.
          div(titulo="Información alfanumérica")
            p.mb-0 Reúne los datos descriptivos que permiten identificar y caracterizar los elementos representados en un Sistema de Información Geográfica. Puede incluir nombres, códigos, fechas, cantidades, categorías, medidas y observaciones, organizados generalmente en tablas de atributos o bases de datos vinculadas con la información espacial
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema2/img_4.png", class="img-fluid")

    Separador

    #t_2_3.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 2.3 Georreferenciación
    .mb-0

    p.mb-5(data-aos="fade-right") Consiste en asignar una posición espacial conocida a un objeto, sitio o registro, utilizando un sistema de coordenadas. Para los especímenes recolectados en campo, las coordenadas permiten vincular físicamente el material biológico con el lugar donde fue obtenido.

    .tarjeta--bg-img.color-acento-botones.rounded-3.p-0.mb-5.overflow-hidden(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0.h-100
        .col-12.col-xl-5.mb-lg-0.mb-3.p-0.align-self-stretch.d-none.d-xl-block
          figure.p-0.m-0.h-100
            img(src="@/assets/curso/tema2/img_5.png" class="img-fluid w-100 h-100 object-fit-cover").p-0
        .col-12.col-xl-7.p-5
          p.mb-0 La información obtenida durante la recolección de especímenes biológicos debe registrarse y organizarse adecuadamente para garantizar su utilidad científica. Este proceso permite relacionar las características de cada organismo con su ubicación geográfica y las condiciones del entorno donde fue encontrado. A continuación, se presenta una secuencia de siete etapas que muestra cómo los datos recopilados en campo se integran en un Sistema de Información Geográfica (SIG), facilitando su consulta, análisis y representación espacial para el estudio de la biodiversidad.

    .row.justify-content-center.align-items-stretch.mb-5
      .col-12.col-lg-9.order-2.order-lg-1.mb-0
        LineaTiempoD.color-secundario-vc
          .row(numero="1" titulo="Observación o captura")
            .col-12.col-lg-10
              p.mb-0 Se observa o captura el organismo en su hábitat natural.
          .row(numero="2" titulo="Toma de coordenadas")
            .col-12.col-lg-10
              p.mb-0 Se registran las coordenadas geográficas (latitud, longitud y altitud).
          .row(numero="3" titulo="Registro en libreta")
            .col-12.col-lg-10
              p.mb-0 La información se anota en la libreta de campo con todos los datos asociados.
          .row(numero="4" titulo="Asignación de código")
            .col-12.col-lg-10
              p.mb-0 Se asigna un código único al espécimen o muestra.
          .row(numero="5" titulo="Base de datos")
            .col-12.col-lg-10
              p.mb-0 Los datos se digitan y almacenan en una base de datos estructurada.
          .row(numero="6" titulo="SIG")
            .col-12.col-lg-10
              p.mb-0 La información se integra en un Sistema de Información Geográfica (SIG).
          .row(numero="7" titulo="Mapa de distribución")
            .col-12.col-lg-10
              p.mb-0 Se genera un mapa con la distribución espacial de los especímenes registrados.
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema2/img_6.png", class="img-fluid")

    .row.justify-content-center.align-items-stretch.mb-5
      .col-12.col-lg-10.mb-5
        .tarjeta.tarjeta--fondo-img-01.py-4.px-5.mb-0.h-100.w-100.d-flex.align-items-center
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema2/img_7.png", class="img-fluid")
            .col-12.col-lg-11.mb-0(data-aos="fade-right")
              p.mb-0 La representación cartográfica de los registros biológicos permite visualizar la distribución de los especímenes en un territorio y relacionar su ubicación con las características del entorno. Mediante un Sistema de Información Geográfica (SIG), es posible integrar datos de diferentes grupos biológicos, tipos de cobertura vegetal y condiciones del hábitat. A continuación, se presenta un ejemplo de mapa de distribución que muestra cómo se organiza e interpreta esta información para facilitar el análisis espacial, el reconocimiento de patrones y el estudio de la biodiversidad.
      .col-12.col-lg-10.mb-0
        .titulo-sexto.color-acento-contenido.mb-5(data-aos="flip-left")
          h5 Figura 2.
          |    Mapa de distribución de especímenes
        figure.mb-0(data-aos="flip-left")
          img(src='@/assets/curso/tema2/img_8.svg', class="img-fluid d-none d-lg-block", alt="La figura presenta un mapa de distribución de especímenes biológicos que permite visualizar su ubicación geográfica en un territorio determinado. Mediante puntos de diferentes colores, representa registros asociados a distintos grupos de organismos y su relación con las características del paisaje. A la derecha, incluye una leyenda que facilita la interpretación de la información y un recuadro con datos de referencia de un espécimen. En conjunto, ilustra cómo los Sistemas de Información Geográfica contribuyen a organizar, representar y analizar información relacionada con la biodiversidad.").mb-0
          img(src='@/assets/curso/tema2/img_9.svg', class="img-fluid d-block d-lg-none", alt="La figura presenta un mapa de distribución de especímenes biológicos que permite visualizar su ubicación geográfica en un territorio determinado. Mediante puntos de diferentes colores, representa registros asociados a distintos grupos de organismos y su relación con las características del paisaje. A la derecha, incluye una leyenda que facilita la interpretación de la información y un recuadro con datos de referencia de un espécimen. En conjunto, ilustra cómo los Sistemas de Información Geográfica contribuyen a organizar, representar y analizar información relacionada con la biodiversidad.").mb-0

    .bg_img_3.mb-3

      .row.justify-content-center.align-items-stretch.mb-5
        .col-12.col-lg-10.mb-5
          p.mb-0(data-aos="fade-right") El registro adecuado de la información asociada a los especímenes biológicos permite documentar su procedencia, ubicación geográfica y condiciones de recolección. Para ello, es necesario diligenciar campos específicos que faciliten la organización, consulta y trazabilidad de los datos, contribuyendo a su aprovechamiento en estudios de biodiversidad y colecciones biológicas.
        .col-12.col-lg-10.mb-0
          SlyderF.circl-arrow.mb-0(columnas="col-12 col-lg-4")
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_11.png", class="img-fluid")
                h4.text-center Departamento
                p.text-center.mb-0 Unidad administrativa de primer nivel. 
                p.text-center.mb-0 Ejemplo: Cesar.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_12.png", class="img-fluid")
                h4.text-center Municipio
                p.text-center.mb-0 Unidad administrativa de segundo nivel. 
                p.text-center.mb-0 Ejemplo: Valledupar.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_13.png", class="img-fluid")
                h4.text-center Localidad/Vereda
                p.text-center.mb-0 Nombre de la localidad, corregimiento o vereda de donde proviene el ejemplar.
                p.text-center.mb-0  Ejemplo: Vereda X.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_14.png", class="img-fluid")
                h4.text-center Latitud
                p.text-center.mb-0 Coordenada geográfica, norte del sitio de muestreo (sistema de referencia WGS 84).
                p.text-center.mb-0 Ejemplo: 10° 15′ 30″ N.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_15.png", class="img-fluid")
                h4.text-center Longitud
                p.text-center.mb-0 Coordenada geográfica, oeste del sitio de muestreo (sistema de referencia WGS 84).
                p.text-center.mb-0 Ejemplo: 73° 35′ 20″ W.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_16.png", class="img-fluid")
                h4.text-center Altitud
                p.text-center.mb-0 Altitud sobre el nivel del mar del sitio de muestreo. 
                p.text-center.mb-0 Ejemplo: 1250 m s. n. m.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_17.png", class="img-fluid")
                h4.text-center Fecha
                p.text-center.mb-0 Fecha en la que se realizó la colecta del ejemplar. 
                p.text-center.mb-0 Ejemplo: 15/05/2026.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_15.png", class="img-fluid")
                h4.text-center Tipo de hábitat
                p.text-center.mb-0 Descripción general del hábitat donde se obtuvo el ejemplar. 
                p.text-center.mb-0 Ejemplo: bosque seco tropical.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_16.png", class="img-fluid")
                h4.text-center Método de obtención
                p.text-center.mb-0 Técnica utilizada para obtener el ejemplar. 
                p.text-center.mb-0 Ejemplo: observación/captura.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema2/img_17.png", class="img-fluid")
                h4.text-center Código del espécimen
                p.text-center.mb-0 Código único asignado al ejemplar en la colección. 
                p.text-center.mb-0 Ejemplo: ABC-001.

    .row.justify-content-center.align-items-center.mb-0
      .col-12.col-lg-10.mb-5(data-aos="zoom-in-right")
        .tarjeta.tarjeta--fondo-img-02.py-4.px-5.mb-0(data-aos="zoom-in-right")
          .row.justify-content-end.align-items-center.mb-0
            .col-12.col-xl-7.mt-5.mb-5.pe-0.pe-xl-5.me-0.me-xl-2
              p.mb-3 A continuación, se invita a consultar el pódcast:
              TarjetaAudio.color-acento-contenido.p-3.mb-0(
                texto="<span style='font-style: normal !important;'>Un espécimen, muchas historias: del bosque al mapa."
                :audio="require_src('@/assets/curso/podcast/222120_CF01_Podcast_01.mp3')"
                tiempo
              )
</template>

<script>
export default {
  name: 'Tema2',
  data: () => ({
    // variables de vue
  }),
}
</script>

<style lang="sass"></style>
