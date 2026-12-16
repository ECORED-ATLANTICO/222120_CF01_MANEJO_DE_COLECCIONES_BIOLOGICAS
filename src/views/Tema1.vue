<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5.overflow-hidden
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span 1
      h1 Especímenes biológicos

    .bloque-texto-t.justify-content-center.align-items-center.mb-0(data-aos="zoom-in-right")
      .bloque-texto-t__img.mb-0
        img(src="@/assets/curso/tema1/img_1.png")
      .bloque-texto-t__texto.texto-largo.col-12.col-lg-10.mb-0
        p.mb-0 Los especímenes biológicos constituyen una fuente fundamental de información para el conocimiento, documentación y conservación de la biodiversidad. Su valor científico no depende únicamente del organismo o material biológico recolectado, sino también de la información que lo acompaña: localidad, coordenadas geográficas, fecha, colector, identificación taxonómica, características del individuo, condiciones del ambiente y método de recolección. En este sentido, un espécimen aislado pierde una parte importante de su valor cuando no está acompañado de información contextual suficiente (Muñoz et al., 2017).

    .row.justify-content-center.align-items-center.mb-3
      .col-6.col-lg-3.mb-4.mb-lg-0
        figure
          img(src="@/assets/curso/tema1/img_2.png", class="img-fluid")
      .col-12.col-lg-9
        p.mb-4(data-aos="fade-right") La recolección científica permite obtener información para inventarios de biodiversidad, estudios ecológicos, taxonómicos, genéticos, filogenéticos, poblacionales y de conservación. El Decreto 1376 de 2013 define la recolección de especímenes como los procesos de captura, remoción o extracción temporal o definitiva del medio natural con propósitos de investigación científica no comercial, integración de inventarios o incremento de los acervos de colecciones científicas o museográficas (Ministerio de Ambiente y Desarrollo Sostenible [MADS], 2013).
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-0
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema1/img_3.png", class="img-fluid")  
            .col-12.col-lg-11.mb-0(data-aos="fade-right")
              p.mb-0 Los especímenes y las muestras asociadas pueden convertirse en fuentes de información de largo plazo. Las colecciones de tejidos, por ejemplo, permiten realizar estudios genéticos, filogenéticos, filogeográficos y poblacionales, además de contribuir al descubrimiento y descripción de especies (Gonzalez & Arenas-Castro, 2017).

    Separador

    #t_1_1.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 1.1 Concepto
    .mb-0

    .bloque-texto-g.color-acento-botones.p-3.p-sm-4.p-md-5.mb-5(data-aos="zoom-in-right")
      .bloque-texto-g__img(
        :style="{'background-image': `url(${require('@/assets/curso/tema1/img_5.png')})`}"
        role="img"
      )
      .bloque-texto-g__texto.p-4
        p.mb-0 Un espécimen biológico es un organismo, ejemplar o material biológico que puede ser recolectado, estudiado, preservado y documentado con fines científicos. Su valor no depende únicamente del material biológico, sino también de la información asociada que permite conocer su procedencia, identificación, características y condiciones de obtención.

    p.mb-5(data-aos="fade-right") De acuerdo con el Decreto 1376 de 2013, por el cual se reglamenta el permiso de recolección de especímenes de especies silvestres de la diversidad biológica con fines de investigación científica no comercial, se entiende por “espécimen de especie silvestre de la diversidad biológica” todo organismo silvestre de la diversidad biológica vivo o muerto, o cualquiera de sus productos, partes o derivados (Ministerio de Ambiente y Desarrollo Sostenible [MADS], 2013).

    .row.justify-content-center.align-items-stretch.mb-5
      .col-12.col-lg-6.mb-4.mb-lg-0
        .tarjeta.color-primario-vc.py-3.px-4.mb-0.h-100.w-100.d-flex.align-items-center
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-2.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema1/img_6.png", class="img-fluid")
            .col-12.col-lg-10.mb-0(data-aos="fade-right")
              p.mb-0 Esta definición es especialmente importante porque amplía el concepto de espécimen más allá del organismo completo. Por tanto, pueden considerarse especímenes, según el contexto de la investigación, tanto individuos vivos o muertos como sus partes, productos o derivados. Esto incluye, por ejemplo, tejidos, órganos, sangre, pelo, plumas, escamas u otros materiales biológicos obtenidos de especies silvestres.
      .col-12.col-lg-6.mb-0(data-aos="fade-right")
        .tarjeta.color-secundario-vc.py-3.px-4.mb-0.h-100.w-100.d-flex.align-items-center
          p.mb-0 De acuerdo con el Decreto 1376 de 2013, por el cual se reglamenta el permiso de recolección de especímenes de especies silvestres de la diversidad biológica con fines de investigación científica no comercial, se entiende por “espécimen de especie silvestre de la diversidad biológica” todo organismo silvestre de la diversidad biológica vivo o muerto, o cualquiera de sus productos, partes o derivados (Ministerio de Ambiente y Desarrollo Sostenible [MADS], 2013).

    .row.justify-content-center.align-items-center.mb-5
      .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
        figure
          img(src="@/assets/curso/tema1/img_7.png", class="img-fluid")
      .col-12.col-lg-11.mb-0(data-aos="fade-right")
        p.mb-0 El mismo Decreto 1376 de 2013 establece que la recolección de especímenes se encuentra asociada a actividades de investigación científica no comercial. El objeto del decreto es precisamente reglamentar el permiso para la recolección de especímenes de especies silvestres de la diversidad biológica con esta finalidad (MADS, 2013).

    .bg_img_1.mb-3

      p.mb-5(data-aos="fade-right") La importancia del espécimen radica, por tanto, en la combinación de los siguientes factores:

      .row.justify-content-center.align-items-center.mb-5
        .col-5.col-lg-2.mb-4.mb-lg-0
          figure
            img(src="@/assets/curso/tema1/img_9.png", class="img-fluid")
        .col-12.col-lg-8
          LineaTiempoE.color-primario
            .row(titulo="1" subtitulo="")
              .col-lg-12.mb-0
                h5.mb-2 Material biológico
                p.mb-0 Organismos o partes de organismos que constituyen el espécimen.
            .row(titulo="2" subtitulo="")
              .col-lg-12.mb-0
                h5.mb-2 Identificación taxonómica
                p.mb-0 Determinación del nombre científico y clasificación taxonómica del espécimen.
            .row(titulo="3" subtitulo="")
              .col-lg-12.mb-0
                h5.mb-2 Ubicación geográfica
                p.mb-0 Información precisa sobre el lugar donde fue recolectado el espécimen.
            .row(titulo="4" subtitulo="")
              .col-lg-12.mb-0
                h5.mb-2 Datos de recolección
                p.mb-0 Información sobre cómo, cuándo, quién y en qué condiciones fue recolectado el espécimen.
            .row(titulo="5" subtitulo="")
              .col-lg-12.mb-0
                h5.mb-2 Conservación / Trazabilidad
                p.mb-0 Condiciones de preservación y métodos que permiten el seguimiento y verificación del historial del espécimen.

    .row.justify-content-center.align-items-center.mb-5
      .col-12.col-lg-10.mb-5
        .cajon.color-acento-contenido.py-3.px-4(data-aos="fade-right")
          p.mb-0 Muñoz et al. (2017) destacan que antes de iniciar la recolección deben diseñarse una hoja de registro y un sistema de identificación. El código debe ser irrepetible y permitir mantener el control de las muestras desde el campo hasta su procesamiento y análisis.
      .col-12.col-lg-10.mb-0
        p.mb-0(data-aos="fade-right") La información asociada es tan importante como el material biológico. Variables biológicas, ambientales, geográficas, sociales y culturales permiten interpretar diferencias y similitudes entre los resultados obtenidos y comprender los factores que pueden determinar la presencia o ausencia de organismos en un sitio determinado (Muñoz et al., 2017).

    .row.justify-content-center.align-items-stretch.mb-5
      .col-12.col-lg-9.order-2.order-lg-1.mb-0
        AcordionA.mb-0(tipo="b" clase-tarjeta="tarjeta color-secundario-vc")
          div(titulo="Identificación")
            p.mb-2 Código único o número de catálogo asignado al espécimen.
            p.mb-0 Ejemplo: CBG-PLT-000123.
          div(titulo="Taxonomía")
            p.mb-2 Reino, filo, clase, orden, familia, género y especie, según corresponda.
            p.mb-0 Ejemplo: <em>Plantae</em>; <em>Magnoliophyta</em>; <em>Magnoliopsida</em>; <em>Rosales</em>; <em>Fabaceae</em>; <em>Inga</em>; <em>Inga edulis</em>.
          div(titulo="Procedencia")
            p.mb-2 País, departamento, municipio, localidad o área de procedencia.
            p.mb-0 Ejemplo: Colombia, Antioquia, Medellín, Reserva Natural El Romeral.
          div(titulo="Geografía")
            p.mb-2 Coordenadas geográficas (latitud, longitud), altitud (m s. n. m.) y sistema de referencia.
            p.mb-0 Ejemplo: 6°15’23” N, 75°34’12” W; 1.540 m s. n. m.; WGS 84.
          div(titulo="Temporalidad")
            p.mb-2 Fecha y hora de colecta.
            p.mb-0 Ejemplo: 15/05/2025, 08:30 h.
          div(titulo="Características del individuo")
            p.mb-2 Sexo, edad, estado reproductivo, medidas morfométricas relevantes y otras características observadas.
            p.mb-0 Ejemplo: macho adulto; en floración; altura: 3,2 m; DAP: 12 cm.
          div(titulo="Conservación")
            p.mb-2 Tipo de preservante o método de conservación, temperatura y condiciones de almacenamiento.
            p.mb-0 Ejemplo: prensado y deshidratado; almacenado a 20 °C y 40 % HR.
          div(titulo="Observaciones")
            p.mb-2 Estado del ejemplar, condiciones de colecta y cualquier circunstancia relevante.
            p.mb-0 Ejemplo: ejemplar en buen estado; colectado en borde de quebrada.
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema1/img_10.png", class="img-fluid")

    Separador

    #t_1_2.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 1.2 Tipos y características de especímenes biológicos
    .mb-0

    .tarjeta--bg-img.color-secundario-v.rounded-3.p-0.mb-5.overflow-hidden(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0.h-100
        .col-12.col-xl-5.mb-lg-0.mb-3.p-0.align-self-stretch.d-none.d-xl-block
          figure.p-0.m-0.h-100
            img(src="@/assets/curso/tema1/img_11.png" class="img-fluid w-100 h-100 object-fit-cover").p-0
        .col-12.col-xl-7.p-5
          p.mb-0 Los especímenes biológicos presentan diferentes características según el organismo del que provienen, su estructura, composición y finalidad científica. Pueden corresponder a organismos completos, partes anatómicas, tejidos, estructuras reproductivas o materiales de origen biológico que permiten estudiar la diversidad de los seres vivos. Su identificación y clasificación son fundamentales para seleccionar las técnicas de recolección, los equipos y los materiales adecuados, teniendo en cuenta las condiciones del entorno y los objetivos del muestreo.

    p.mb-5(data-aos="fade-right") En el trabajo de campo y las colecciones biológicas, es importante reconocer estas diferencias, ya que cada tipo de espécimen requiere procedimientos específicos de manipulación, registro y conservación. Asimismo, deben considerarse su integridad, las condiciones de bioseguridad, los principios bioéticos y la normativa ambiental aplicable.

    .subtitulo-destacado.mb-5
      .subtitulo-destacado__fondo
        h4.subtitulo-destacado__texto Tipos de especímenes biológicos

    p.mb-5(data-aos="fade-right") Los especímenes pueden clasificarse de acuerdo con la naturaleza del material recolectado y sus características. A continuación, se presentan los principales tipos, acompañados de ejemplos relacionados con el estudio de la biodiversidad.

    .row.justify-content-center.align-items-center.mb-5
      .col-12.col-lg-8.order-1.order-lg-2.mb-5.mb-lg-0
        TabsA.color-primario-vo.uno(data-aos="zoom-in-right")
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Organismos completos")
            p.mb-3 Individuos enteros que permiten examinar sus estructuras externas, características morfológicas y rasgos de identificación taxonómica.
            p.mb-0 Ejemplo: un insecto recolectado para una colección entomológica.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Especímenes vegetales")
            p.mb-3 Plantas completas o partes representativas que permiten estudiar estructuras vegetativas y reproductivas, como hojas, tallos, raíces, flores y frutos.
            p.mb-0 Ejemplo: una rama con hojas, flores y frutos destinada a un herbario.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Tejidos biológicos")
            p.mb-3 Fragmentos de tejido animal, vegetal o fúngico que pueden utilizarse en estudios genéticos, moleculares, anatómicos o fisiológicos.
            p.mb-0 Ejemplo: una pequeña muestra de tejido foliar para análisis de ADN.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Estructuras reproductivas")
            p.mb-3 Materiales asociados con los procesos reproductivos de los organismos, útiles para estudiar su identificación, reproducción y diversidad.
            p.mb-0 Ejemplo: semillas, frutos, huevos o esporas.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Muestras de microorganismos")
            p.mb-3 Materiales que contienen organismos microscópicos y requieren procedimientos específicos para su obtención, identificación y manejo seguro.
            p.mb-0 Ejemplo: una muestra ambiental destinada al estudio de microorganismos del suelo.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Restos y estructuras biológicas")
            p.mb-3 Partes desprendidas o restos de organismos que permiten obtener información morfológica, taxonómica o genética.
            p.mb-0 Ejemplo: plumas, pelos, huesos, exoesqueletos o conchas.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Muestras biológicas no invasivas")
            p.mb-3 Materiales obtenidos sin necesidad de capturar o manipular directamente al organismo, dependiendo del procedimiento utilizado.
            p.mb-0 Ejemplo: heces, pelos desprendidos o plumas encontradas en el ambiente.
      .col-8.col-lg-4.order-1.order-lg-2.mb-5.mb-lg-0(data-aos="fade-up")
        figure
          img(src="@/assets/curso/tema1/img_13.png", class="img-fluid")

    .bg_img_2.mb-3

      .subtitulo-destacado.mb-5
        .subtitulo-destacado__fondo
          h4.subtitulo-destacado__texto Características de los especímenes biológicos

      p.mb-5(data-aos="fade-right") Para realizar una recolección adecuada, es necesario reconocer las características que permiten describir los especímenes, diferenciarlos y determinar los procedimientos técnicos requeridos.

      .row.justify-content-center.align-items-center.mb-5
        .col-12.col-lg-10.mb-5(data-aos="fade-right")
          SlyderF.circl-arrow.mb-0(columnas="col-12 col-lg-4")
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_15.png", class="img-fluid")
                h4.text-center Morfológicas
                p.text-center.mb-0 Rasgos externos relacionados con la forma, el tamaño, el color y la estructura del organismo.
                p.text-center.mb-0 Ejemplo: forma de las hojas, coloración de las alas o características del caparazón.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_16.png", class="img-fluid")
              h4.text-center Anatómicas
              p.text-center.mb-0 Particularidades de las estructuras y órganos internos que permiten estudiar la organización del organismo.
              p.text-center.mb-0 Ejemplo: estructura interna de un tallo o disposición de órganos en un animal.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_17.png", class="img-fluid")
              h4.text-center Morfométricas
              p.text-center.mb-0 Medidas cuantitativas de las estructuras biológicas, obtenidas mediante instrumentos apropiados.
              p.text-center.mb-0 Ejemplo: longitud corporal de un pez o diámetro de un tallo.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_18.png", class="img-fluid")
              h4.text-center Fisiológicas
              p.text-center.mb-0 Características relacionadas con el funcionamiento de los organismos y sus procesos vitales.
              p.text-center.mb-0 Ejemplo: estado reproductivo, desarrollo fisiológico o actividad metabólica.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_19.png", class="img-fluid")
              h4.text-center Taxonómicas
              p.text-center.mb-0 Rasgos utilizados para reconocer, diferenciar y clasificar los organismos en grupos biológicos.
              p.text-center.mb-0 Ejemplo: características florales que permiten identificar una familia botánica.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_20.png", class="img-fluid")
              h4.text-center Genéticas y moleculares
              p.text-center.mb-0 Propiedades del material hereditario que pueden analizarse mediante técnicas especializadas.
              p.text-center.mb-0 Ejemplo: secuencias de ADN utilizadas para apoyar la identificación de una especie.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_21.png", class="img-fluid")
              h4.text-center Estado físico
              p.text-center.mb-0 Condiciones observables de integridad, deterioro o conservación del material biológico.
              p.text-center.mb-0 Ejemplo: un espécimen vegetal sin daños visibles en sus estructuras reproductivas.
            .tarjeta.color-acento-botones-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema1/img_22.png", class="img-fluid")
              h4.text-center Procedencia ecológica
              p.text-center.mb-0 Información relacionada con el hábitat y las condiciones ambientales donde se encuentra el organismo.
              p.text-center.mb-0 Ejemplo: planta registrada en un bosque húmedo tropical o insecto encontrado en un humedal.

    Separador

    #t_1_3.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 1.3 Hábitat
    .mb-0

    .bloque-texto-t.justify-content-center.align-items-center.mb-0(data-aos="zoom-in-right")
      .bloque-texto-t__img.mb-0
        img(src="@/assets/curso/tema1/img_23.png")
      .bloque-texto-t__texto.texto-largo.col-12.col-lg-10.mb-0
        p.mb-0 El hábitat corresponde al conjunto de condiciones ambientales y espaciales en las cuales se desarrolla un organismo. Para el estudio de especímenes biológicos, conocer el hábitat es fundamental porque permite relacionar el ejemplar con las condiciones que caracterizan el lugar donde fue encontrado.

    .row.justify-content-center.align-items-center.mb-5
      .col-12.col-lg-5.mb-4.mb-lg-0
        p.mb-0(data-aos="fade-right") La información de hábitat no debe limitarse a una descripción general del paisaje. En los inventarios de biodiversidad es necesario registrar información que permita reconstruir las condiciones del sitio de observación o muestreo. El manual de inventarios de biodiversidad incorpora un componente específico dedicado a la documentación y descripción geográfica de los sitios de observación y muestreo (Villarreal et al., 2004).
      .col-12.col-lg-7.mb-4.mb-lg-0
        .tarjeta.color-secundario-vc.py-3.px-4.mb-0.h-100.w-100
          p.mb-3 Entre los datos de interés se encuentran:
          .row.justify-content-center.align-items-center.mb-0
            .col-12.col-lg-6.mb-0
              ul.lista-ul.color-secundario.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Localidad.
                li.mb-0
                  i.lista-ul__vineta
                  | Municipio y departamento.
                li.mb-0
                  i.lista-ul__vineta
                  | Coordenadas geográficas.
                li.mb-0
                  i.lista-ul__vineta
                  | Altitud.
                li.mb-0
                  i.lista-ul__vineta
                  | Fecha y hora.
            .col-12.col-lg-6.mb-0
              ul.lista-ul.color-secundario.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Tipo de cobertura o ecosistema.
                li.mb-0
                  i.lista-ul__vineta
                  | Condiciones ambientales.
                li.mb-0
                  i.lista-ul__vineta
                  | Características del sitio de muestreo.
                li.mb-0
                  i.lista-ul__vineta
                  | Método de captura u observación.
                li.mb-0
                  i.lista-ul__vineta
                  | Información del individuo o especie.

    .row.justify-content-center.align-items-stretch.mb-5
      .col-12.col-lg-10.mb-5
        .tarjeta.color-primario-vc.py-4.px-5.mb-0.h-100.w-100.d-flex.align-items-center
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema1/img_24.png", class="img-fluid")
            .col-12.col-lg-11.mb-0(data-aos="fade-right")
              p.mb-0 El registro conjunto de estas variables permite analizar la relación entre los organismos y su ambiente. Muñoz et al. (2017) señalan que los datos asociados a la muestra permiten interpretar los resultados y realizar análisis que integren las variables ambientales, geográficas y biológicas.
      .col-12.col-lg-10.mb-5
        p.mb-0(data-aos="fade-right") El hábitat también debe considerarse al momento de planificar la recolección. La normativa ambiental suministrada establece que el número de muestras, la frecuencia y los sitios de muestreo deben determinarse de manera que se eviten efectos negativos sobre las especies y los ecosistemas, incluyendo la sobre colecta y la afectación de lugares críticos para la reproducción o de ciclos biológicos (MADS, 2013).
      .col-12.col-lg-10.mb-0
        .titulo-sexto.color-acento-contenido.mb-5(data-aos="flip-left")
          h5 Figura 1.
          |    Relación entre espécimen, habitad e información asociada
        figure.mb-0(data-aos="flip-left")
          img(src='@/assets/curso/tema1/img_25.svg', class="img-fluid d-none d-lg-block", alt="La figura presenta un esquema circular que ilustra la relación entre los especímenes biológicos, su entorno natural y la información asociada a su recolección. Está organizada en ocho etapas conectadas mediante flechas que indican una secuencia ordenada. Cada sección contiene un número, una ilustración y una breve descripción que facilita la comprensión del proceso. En el centro se encuentra el tema principal, mientras que los colores diferenciados permiten identificar cada etapa. En conjunto, destaca la importancia de documentar y conservar adecuadamente la información biológica. ").mb-0
          img(src='@/assets/curso/tema1/img_26.svg', class="img-fluid d-block d-lg-none", alt="La figura presenta un esquema circular que ilustra la relación entre los especímenes biológicos, su entorno natural y la información asociada a su recolección. Está organizada en ocho etapas conectadas mediante flechas que indican una secuencia ordenada. Cada sección contiene un número, una ilustración y una breve descripción que facilita la comprensión del proceso. En el centro se encuentra el tema principal, mientras que los colores diferenciados permiten identificar cada etapa. En conjunto, destaca la importancia de documentar y conservar adecuadamente la información biológica. ").mb-0
</template>

<script>
export default {
  name: 'Tema1',
  data: () => ({
    // variables de vue
  }),
}
</script>

<style lang="sass"></style>
