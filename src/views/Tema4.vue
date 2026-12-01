<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5.overflow-hidden
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span 4
      h1 Normatividad ambiental y de seguridad y salud en el trabajo	

    .bloque-texto-t.justify-content-center.align-items-center.mb-0(data-aos="zoom-in-right")
      .bloque-texto-t__img.mb-0
        img(src="@/assets/curso/tema4/img_1.png")
      .bloque-texto-t__texto.texto-largo.col-12.col-lg-10.mb-0
        p.mb-0 Las actividades de recolección de especímenes biológicos requieren una planificación responsable que garantice el respeto por los ecosistemas, la protección de la biodiversidad y el bienestar de las personas involucradas. Durante el trabajo de campo, es fundamental reconocer las condiciones del entorno, prevenir posibles riesgos y aplicar procedimientos que reduzcan los impactos sobre los organismos y sus hábitats. Asimismo, se deben considerar las disposiciones vigentes que orientan el desarrollo de estas actividades, promoviendo prácticas seguras, éticas y responsables en los procesos de muestreo, manipulación y recolección de material biológico.

    Separador

    #t_4_1.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 4.1 Normativa ambiental
    .mb-0

    .bloque-texto-g.color-acento-botones.p-3.p-sm-4.p-md-5.mb-5(data-aos="zoom-in-right")
      .bloque-texto-g__img(
        :style="{'background-image': `url(${require('@/assets/curso/tema4/img_2.png')})`}"
        role="img"
      )
      .bloque-texto-g__texto.p-4
        p.mb-0 El documento normativo suministrado corresponde al Decreto 1376 de 2013, expedido por el Ministerio de Ambiente y Desarrollo Sostenible, mediante el cual se reglamentó el permiso de recolección de especímenes de especies silvestres de la diversidad biológica con fines de investigación científica no comercial. El decreto establece su aplicación a actividades de recolección realizadas en el territorio nacional y señala que deben observarse, además, las disposiciones relacionadas con bioseguridad, salud pública y sanidad animal y vegetal (MADS, 2013).

    .row.justify-content-center.align-items-center.mb-3
      .col-12.col-lg-9
        .tarjeta.color-primario-vc.py-3.px-4.mb-4.h-100.w-100.d-flex.align-items-center
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-2.mb-4.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema4/img_3.png", class="img-fluid")
            .col-12.col-lg-10.mb-0(data-aos="fade-right")
              p.mb-0 El permiso constituye un elemento central para la recolección científica. El documento distingue entre:
              ul.lista-ul.color-secundario.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  |  Permiso Marco de Recolección.
                li.mb-0
                  i.lista-ul__vineta
                  |  Permiso Individual de Recolección.
        p.mb-0(data-aos="fade-right") Las instituciones nacionales de investigación que desarrollen programas de investigación científica no comercial pueden solicitar un Permiso Marco de Recolección. El decreto también contempla la recolección con fines docentes y educativos a nivel universitario dentro de un permiso marco vigente (MADS, 2013).
      .col-6.col-lg-3.mb-4.mb-lg-0
        figure
          img(src="@/assets/curso/tema4/img_4.png", class="img-fluid")

    .row.justify-content-center.align-items-center.mb-5
      .col-2.col-lg-1.mb-4.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
        figure
          img(src="@/assets/curso/tema4/img_5.png", class="img-fluid")
      .col-12.col-lg-9.mb-0
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-0
          p.mb-0(data-aos="fade-right") La autoridad competente depende del territorio donde se realice la actividad. El documento señala la competencia de las Corporaciones Autónomas Regionales o de Desarrollo Sostenible, grandes centros urbanos, ANLA cuando la actividad involucra jurisdicciones de dos o más autoridades y Parques Nacionales Naturales cuando la recolección se realiza dentro de áreas del Sistema de Parques Nacionales Naturales (MADS, 2013). 

    .row.justify-content-center.align-items-center.mb-5
      .col-12.col-lg-10.mb-4.mb-lg-0
        .subtitulo-destacado.mb-5
          .subtitulo-destacado__fondo
            h4.subtitulo-destacado__texto.ms-3 Obligaciones asociadas a la recolección
      .col-12.col-lg-10.mb-4
        p.mb-0(data-aos="fade-right") Entre las obligaciones establecidas en el documento se encuentran:
        
    .row.justify-content-center.align-items-center.mb-5
      .col-6.col-lg-3.mb-4.mb-lg-0
        .avatar
          figure
            img(src="@/assets/curso/tema4/img_6.png", class="img-fluid").img250
      .col-12.col-lg-9.mb-4.position-relative
        ol.lista-tarjetas(role="list")
          li.item-tarjeta
            img.item-tarjeta__numero(src="@/assets/curso/tema4/img_7.png" alt="")
            p Registrar y reportar la información del material recolectado.
          li.item-tarjeta
            img.item-tarjeta__numero(src="@/assets/curso/tema4/img_8.png" alt="")
            p Depositar los especímenes en colecciones biológicas registradas cuando corresponda.
          li.item-tarjeta
            img.item-tarjeta__numero(src="@/assets/curso/tema4/img_9.png" alt="")
            p Presentar los informes asociados a las actividades de recolección.
          li.item-tarjeta
            img.item-tarjeta__numero(src="@/assets/curso/tema4/img_10.png" alt="")
            p Realizar los muestreos de manera que no se afecten las especies o los ecosistemas.
          li.item-tarjeta
            img.item-tarjeta__numero(src="@/assets/curso/tema4/img_11.png" alt="")
            p Suministrar al Sistema de Información en Biodiversidad de Colombia (SiB) la información asociada a los especímenes.
          li.item-tarjeta
            img.item-tarjeta__numero(src="@/assets/curso/tema4/img_12.png" alt="")
            p Obtener autorizaciones adicionales cuando se pretenda recolectar especies amenazadas, vedadas o endémicas.
          li.item-tarjeta
            img.item-tarjeta__numero(src="@/assets/curso/tema4/img_13.png" alt="")
            p Obtener las autorizaciones correspondientes cuando la actividad se realice dentro del Sistema de Parques Nacionales Naturales (MADS, 2013).

    p.mb-5(data-aos="fade-right") La información asociada a los especímenes tiene, por tanto, una función ambiental y científica. El decreto establece la obligación de suministrarla al SiB, reforzando la relación entre las actividades de campo, las colecciones biológicas y los sistemas nacionales de información sobre biodiversidad.
    p.mb-5(data-aos="fade-right") Asimismo, el documento establece que los especímenes o muestras obtenidos bajo el permiso de investigación científica no pueden ser aprovechados con fines comerciales (MADS, 2013).

    .bg_img_7.mb-3

      .titulo-sexto.color-acento-contenido(data-aos="zoom-in-right")
        h5 Tabla 3.
        | Aspectos normativos para la recolección de especímenes biológicos
      .tabla-a.mb-5(data-aos="flip-left")
        table
          thead
            tr
              th.col-auto.col-lg-2 Aspecto
              th.col-auto.col-lg-10 Consideración y detalle clave
          tbody
            tr.bg-table-01
              td.text-center
                strong Actividad
              td.text-start Recolección de especímenes silvestres. Comprende la obtención de organismos, muestras o partes de ellos del medio natural con fines científicos.
            tr.bg-table-02
              td.text-center
                strong Finalidad
              td.text-start Investigación científica no comercial. La recolección debe tener un propósito científico, educativo o de conservación y no fines comerciales.
            tr.bg-table-01
              td.text-center
                strong Autorización
              td.text-start Permiso de Recolección, según corresponda. Se requiere autorización previa expedida por la autoridad ambiental competente, según la normativa vigente.
            tr.bg-table-02
              td.text-center
                strong Autoridad
              td.text-start Depende de la jurisdicción. La autoridad competente puede ser nacional, regional o local, dependiendo del área y del grupo biológico.
            tr.bg-table-01
              td.text-center
                strong Especies especiales
              td.text-start Autorizaciones específicas cuando aplique. Especies amenazadas, en veda, endémicas o sujetas a algún régimen especial requieren permisos adicionales.
            tr.bg-table-02
              td.text-center
                strong Áreas protegidas
              td.text-start Autorización de la autoridad competente. La recolección en áreas del Sistema Nacional de Áreas Protegidas puede requerir permisos adicionales y condiciones específicas.
            tr.bg-table-01
              td.text-center
                strong Registro
              td.text-start Información completa del material recolectado. Debe registrarse de forma veraz, completa y legible la información del evento de muestreo y del espécimen.
            tr.bg-table-02
              td.text-center
                strong Colección
              td.text-start Depósito en colección registrada cuando corresponda. Los especímenes deben ser depositados en una colección biológica registrada y reconocida, conforme a la normativa.
            tr.bg-table-01
              td.text-center
                strong Información
              td.text-start Suministro de datos al SiB. La información asociada a la recolección debe ser compartida con el Sistema de Información sobre Biodiversidad de Colombia (SiB).
            tr.bg-table-02
              td.text-center
                strong Impacto
              td.text-start Evitar sobrecolecta y afectación de ecosistemas. La recolección debe minimizar el impacto ambiental, asegurando la sostenibilidad de las poblaciones y los ecosistemas.

    Separador

    #t_4_2.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 4.2 Gestión de seguridad y salud en el trabajo
    .mb-0

    .tarjeta--bg-img.color-secundario-v.rounded-3.p-0.mb-5.overflow-hidden(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0.h-100
        .col-12.col-xl-5.mb-lg-0.mb-3.p-0.align-self-stretch.d-none.d-xl-block
          figure.p-0.m-0.h-100
            img(src="@/assets/curso/tema4/img_15.png" class="img-fluid w-100 h-100 object-fit-cover").p-0
        .col-12.col-xl-7.p-5
          p.mb-0 La manipulación de fauna silvestre y muestras biológicas puede representar riesgos físicos, químicos y biológicos. Entre los riesgos biológicos se encuentra la exposición a agentes zoonóticos que pueden estar presentes en sangre, saliva, orina, heces y otros fluidos corporales de los animales (Carreño et al., 2026).

    .row.justify-content-center.align-items-stretch.mb-3
      .col-12.col-lg-10.mb-5
        p.mb-0(data-aos="flip-left") Durante la recolección de especímenes biológicos pueden presentarse situaciones que comprometan la seguridad del personal y la integridad de las muestras. Por ello, es importante reconocer los principales riesgos y aplicar medidas preventivas que permitan desarrollar las actividades de campo de manera segura y responsable. La siguiente figura presenta algunas de estas situaciones y las acciones recomendadas para prevenirlas. Entre los riesgos y las medidas preventivas durante la manipulación básicas se encuentran:
      .col-12.col-lg-10.mb-0
        .titulo-sexto.color-acento-contenido.mb-3(data-aos="flip-left")
          h5 Figura 6.
          |    Riesgos y medidas preventivas durante la manipulación
        figure.mb-0(data-aos="flip-left")
          img(src='@/assets/curso/tema4/img_16.svg', class="img-fluid d-none d-lg-block", alt="La figura presenta una tabla informativa organizada en columnas y filas que relaciona diferentes situaciones de riesgo con las medidas preventivas aplicables durante la recolección de especímenes biológicos. Su diseño incorpora íconos ilustrativos, colores diferenciados y textos explicativos que facilitan la identificación visual de cada elemento. La información se distribuye de manera ordenada para favorecer la comprensión de las condiciones de seguridad que deben considerarse durante el trabajo de campo y la manipulación de muestras, promoviendo prácticas responsables que contribuyan a prevenir accidentes y proteger al personal.").mb-0
          img(src='@/assets/curso/tema4/img_17.svg', class="img-fluid d-block d-lg-none", alt="La figura presenta una tabla informativa organizada en columnas y filas que relaciona diferentes situaciones de riesgo con las medidas preventivas aplicables durante la recolección de especímenes biológicos. Su diseño incorpora íconos ilustrativos, colores diferenciados y textos explicativos que facilitan la identificación visual de cada elemento. La información se distribuye de manera ordenada para favorecer la comprensión de las condiciones de seguridad que deben considerarse durante el trabajo de campo y la manipulación de muestras, promoviendo prácticas responsables que contribuyan a prevenir accidentes y proteger al personal.").mb-0

    Separador

    #t_4_3.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 4.3 Modelo integrado de seguridad durante la recolección de especímenes biológicos
    .mb-0

    .row.justify-content-center.align-items-center.mb-5
      .col-12.col-lg-9.order-2.order-lg-1.mb-0
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-4
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema4/img_18.png", class="img-fluid")  
            .col-12.col-lg-11.mb-0(data-aos="fade-right")
              p.mb-0 El modelo integrado de seguridad durante la recolección de especímenes biológicos es un enfoque que articula acciones de prevención, protección y control para desarrollar las actividades de muestreo en condiciones seguras y responsables. Su aplicación permite reconocer los peligros presentes en el entorno, establecer medidas preventivas y organizar los procedimientos necesarios para proteger al personal, preservar la integridad de las muestras y reducir los impactos sobre los ecosistemas. 
        p.mb-0(data-aos="fade-right") Este modelo promueve la participación del equipo de trabajo, el uso adecuado de los recursos y el cumplimiento de los protocolos establecidos, integrando la seguridad en cada etapa del proceso, desde la planeación hasta la finalización de las actividades de campo. La siguiente figura presenta una secuencia de acciones que orientan el desarrollo de prácticas seguras, responsables y acordes con las condiciones del entorno y los protocolos establecidos.
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema4/img_19.png", class="img-fluid")

    .row.justify-content-center.align-items-stretch.mb-3
      .col-12.col-lg-10.mb-5
        .titulo-sexto.color-acento-contenido.mb-3(data-aos="flip-left")
          h5 Figura 7.
          |    Modelo integrado de seguridad durante la recolección
        figure.mb-0(data-aos="flip-left")
          img(src='@/assets/curso/tema4/img_20.svg', class="img-fluid d-none d-lg-block", alt="La figura presenta un esquema circular que ilustra la relación entre los especímenes biológicos, su entorno natural y la información asociada a su recolección. Está organizada en ocho etapas conectadas mediante flechas que indican una secuencia ordenada. Cada sección contiene un número, una ilustración y una breve descripción que facilita la comprensión del proceso. En el centro se encuentra el tema principal, mientras que los colores diferenciados permiten identificar cada etapa. En conjunto, destaca la importancia de documentar y conservar adecuadamente la información biológica.").mb-0
          img(src='@/assets/curso/tema4/img_21.svg', class="img-fluid d-block d-lg-none", alt="La figura presenta un esquema circular que ilustra la relación entre los especímenes biológicos, su entorno natural y la información asociada a su recolección. Está organizada en ocho etapas conectadas mediante flechas que indican una secuencia ordenada. Cada sección contiene un número, una ilustración y una breve descripción que facilita la comprensión del proceso. En el centro se encuentra el tema principal, mientras que los colores diferenciados permiten identificar cada etapa. En conjunto, destaca la importancia de documentar y conservar adecuadamente la información biológica.").mb-0

    .row.justify-content-center.align-items-center.mb-0
      .col-12.col-lg-10.mb-5(data-aos="zoom-in-right")
        .tarjeta.tarjeta--fondo-img-02.py-4.px-5.mb-0(data-aos="zoom-in-right")
          .row.justify-content-end.align-items-center.mb-0
            .col-12.col-xl-7.mt-5.mb-5.pe-0.pe-xl-5.me-0.me-xl-2
              p.mb-3 A continuación, se invita al siguiente pódcast:
              TarjetaAudio.color-acento-contenido.p-3.mb-0(
                texto="<span style='font-style: normal !important;'>Un espécimen, muchas historias: del bosque al mapa."
                :audio="require_src('@/assets/curso/podcast/podcast1.mp3')"
                tiempo
              )
</template>

<script>
export default {
  name: 'Tema4',
  data: () => ({
    // variables de vue
  }),
}
</script>

<style lang="sass"></style>
