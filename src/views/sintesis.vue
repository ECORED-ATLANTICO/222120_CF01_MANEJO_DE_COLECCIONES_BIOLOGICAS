<template lang="pug">
.curso-main-container.pb-3
  BannerInterno(icono="fas fa-sitemap" titulo="Síntesis")
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5
    .row.justify-content-center.align-items-center.mb-3
      .col-6.col-lg-3.mb-4.mb-lg-0
        figure
          img(src="@/assets/curso/sintesis/img_1.png", class="img-fluid")
      .col-12.col-lg-9
        .p.mb-4(data-aos="fade-right") 
          La El componente formativo Fundamentos para la recolección de especímenes ha permitido al aprendiz fortalecer sus conocimientos sobre los tipos, características y hábitats de los especímenes biológicos, así como el uso de Sistemas de Información Geográfica (SIG) y herramientas de georreferenciación. Se abordaron las técnicas de recolección y manipulación, los tipos de muestreo, los criterios de representatividad y los procedimientos de planeación. Asimismo, se reconocieron los materiales, insumos, equipos y herramientas necesarios para desarrollar actividades de campo organizadas y confiables.
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-0(data-aos="fade-right") 
          p.mb-0 Finalmente, se estudiaron las disposiciones de la normativa ambiental y los principios de seguridad y salud en el trabajo aplicables a la recolección de especímenes biológicos. Se destacó la identificación de peligros, la prevención de riesgos y la aplicación de medidas de bioseguridad. Estos conocimientos fortalecen las capacidades del aprendiz para apoyar procesos de muestreo y recolección de manera técnica, segura y responsable, contribuyendo a la protección de la biodiversidad.

    .row.justify-content-center
      .col-lg-12.mb-5.bgs.p-4.brad
        figure
          img(src="@/assets/curso/sintesis/sintesis.svg", alt="Estructura jerárquica sobre los fundamentos para la recolección de especímenes. Presenta cuatro áreas principales: especímenes biológicos, sistemas de información geográfica y georreferenciación, recolección y manipulación de especímenes, y normativa ambiental y de seguridad y salud en el trabajo. Cada área desarrolla conceptos, procesos, recursos, criterios técnicos y lineamientos necesarios para la identificación, localización, muestreo, manejo y recolección segura de especímenes biológicos.")
      .col-auto
        a.anexo.mb-5(:href="obtenerLink('/downloads/Sintesis.pdf')" target="_blank")
          .anexo__icono
            img(src="@/assets/bullets/icono-pdf.svg")
          .anexo__texto
            p Anexo. Síntesis

</template>

<script>
export default {
  name: 'Sintesis',
  data: () => ({
    // variables de vue
  }),
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
  updated() {
    this.$aosRefresh()
  },
}
</script>

<style lang="sass"></style>
