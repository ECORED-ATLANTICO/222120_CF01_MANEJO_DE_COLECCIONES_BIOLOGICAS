<template lang="pug">
.curso-main-container.introduccion
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5.overflow-hidden
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span
          i.fas.fa-info
      h1 Introducción

    .tarjeta--bg-img.color-acento-botones.rounded-3.p-0.mb-5.overflow-hidden(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0.h-100
        .col-12.col-xl-5.mb-lg-0.mb-3.p-0.align-self-stretch.d-none.d-xl-block
          figure.p-0.m-0.h-100
            img(src="@/assets//curso/introduccion/img_1.png" class="img-fluid w-100 h-100 object-fit-cover").p-0
        .col-12.col-xl-7.p-5
          p.mb-0 Los especímenes biológicos son una fuente esencial para conocer, documentar y conservar la biodiversidad. Su manejo requiere mucho más que recolectar organismos: implica planear el muestreo, seleccionar técnicas y equipos, georreferenciar, manipular, preservar, transportar y garantizar la trazabilidad de cada muestra. 

    .row.justify-content-center.align-items-center.mb-5
      .col-2.col-lg-1.mb-4.mb-lg-0.d-none.d-lg-block(data-aos="zoom-in-right")
        figure
          img(src="@/assets//curso/introduccion/img_2.png", class="img-fluid")  
      .col-12.col-lg-11.mb-0(data-aos="zoom-in-right")
        p.mb-0 En este componente, el aprendiz abordará estos procesos desde criterios científicos, técnicos, ambientales y de seguridad, mediante ejemplos relacionados con el trabajo de campo y las colecciones biológicas. El propósito es comprender que cada espécimen también representa una historia: dónde fue encontrado, cuándo, cómo, por quién y en qué condiciones.
</template>

<script>
export default {
  name: 'Introduccion',
  data: () => ({
    // variables de vue
  }),
}
</script>

<style lang="sass"></style>
