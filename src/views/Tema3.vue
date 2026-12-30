<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5.overflow-hidden
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span 3
      h1 Recolección y manipulación de especímenes

    .row.justify-content-center.align-items-center.mb-3
      .col-6.col-lg-3.mb-4.mb-lg-0
        figure
          img(src="@/assets/curso/tema3/img_1.png", class="img-fluid")
      .col-12.col-lg-9
        p.mb-4(data-aos="fade-right") La recolección de especímenes es una actividad que requiere planificación científica, criterios técnicos, consideración del bienestar de los organismos, medidas de bioseguridad y cumplimiento de los requisitos ambientales aplicables.
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-0
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema3/img_2.png", class="img-fluid")  
            .col-12.col-lg-11.mb-0(data-aos="fade-right")
              p.mb-0 El proceso no comienza en el momento de capturar el organismo. Antes de salir a campo deben definirse el objetivo del muestreo, los grupos biológicos, los sitios, métodos de captura, materiales, sistemas de identificación, mecanismos de preservación, transporte y destino final del material.

    p.mb-0(data-aos="fade-right") La normativa ambiental suministrada establece que la recolección comprende la captura, remoción o extracción temporal o definitiva de especímenes del medio natural para fines científicos no comerciales, inventarios o incremento de colecciones científicas y museográficas (MADS, 2013).

    Separador

    #t_3_1.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 3.1 Técnicas de recolección
    .mb-0

    .bloque-texto-t.justify-content-center.align-items-center.mb-0(data-aos="zoom-in-right")
      .bloque-texto-t__img.mb-0
        img(src="@/assets/curso/tema3/img_3.png")
      .bloque-texto-t__texto.col-12.col-lg-10.mb-0
        p.mb-0 Son procedimientos científicos utilizados para obtener organismos completos, partes de estos o muestras de origen biológico, con el propósito de estudiar, identificar y documentar la biodiversidad. Su aplicación depende del grupo biológico, las características del hábitat, los objetivos del muestreo y las condiciones ambientales del lugar donde se desarrolla la investigación.

    .row.justify-content-center.align-items-center.mb-5
      .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
        figure
          img(src="@/assets/curso/tema3/img_4.png", class="img-fluid")
      .col-12.col-lg-11.mb-0(data-aos="fade-right")
        p.mb-0 La selección de una técnica adecuada permite obtener muestras representativas, conservar sus características de interés científico y reducir las alteraciones sobre los organismos y sus ecosistemas. Para ello, es necesario utilizar equipos apropiados, aplicar protocolos de bioseguridad, respetar los principios de bienestar animal y cumplir la normativa ambiental vigente.

    p.mb-5(data-aos="fade-right") Los métodos pueden agruparse en:

    .titulo-sexto.color-acento-contenido(data-aos="zoom-in-right")
      h5 Tabla 1.
      | Métodos de recolección
    .tabla-a.mb-5(data-aos="flip-left")
      table
        thead
          tr
            th.col-auto.col-lg-3 Método
            th.col-auto.col-lg-9 Descripción
        tbody
          tr.bg-table-01
            td.text-center Observación directa
            td.text-start Consiste en registrar individuos sin capturarlos. Puede complementarse con fotografías, grabaciones, conteos y registro de coordenadas. Es especialmente útil cuando el objetivo es obtener información de presencia, comportamiento o distribución.
          tr.bg-table-02
            td.text-center Métodos de captura
            td.text-start Dependiendo del grupo biológico pueden utilizarse diferentes dispositivos. En mamíferos pequeños, Carreño <em>et al.</em> (2026) mencionan trampas Sherman, Tomahawk, trampas de golpe y trampas de caída; para mamíferos voladores se utilizan redes de niebla y trampas de arpa.
          tr.bg-table-01
            td.text-center Recolección de muestras no invasivas
            td.text-start Incluye la obtención de materiales como heces, pelo, plumas, secreciones y otros elementos que pueden obtenerse sin realizar procedimientos invasivos sobre el individuo. Estas muestras pueden disminuir el impacto sobre los animales y, en algunos casos, permiten obtener información genética, parasitológica, hormonal o microbiológica.
          tr.bg-table-02
            td.text-center Recolección de tejidos
            td.text-start Cuando el objetivo sea realizar análisis genéticos, los tejidos deben recolectarse evitando contaminación y deterioro. Gonzalez y Arenas-Castro (2017) resaltan el valor de las colecciones de tejidos como repositorios de información genética para estudios filogenéticos, filogeográficos y poblacionales. La guía de Soto-Calderón <em>et al.</em> (2023) contempla muestras de sangre, escamas, plumas, pelo, tejidos, heces, secreciones y otros materiales.
          tr.bg-table-01
            td.text-center Recolección de especímenes muertos
            td.text-start Los animales encontrados muertos pueden constituir muestras de oportunidad. Muñoz et al. (2017) destacan que individuos encontrados muertos por accidentes u otras causas pueden proporcionar información valiosa, siempre que se aproveche adecuadamente la oportunidad y se documente su procedencia.

    .tarjeta--bg-img.color-acento-botones.rounded-3.p-0.mb-5.overflow-hidden(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0.h-100
        .col-12.col-xl-5.mb-lg-0.mb-3.p-0.align-self-stretch.d-none.d-xl-block
          figure.p-0.m-0.h-100
            img(src="@/assets/curso/tema3/img_5.png" class="img-fluid w-100 h-100 object-fit-cover").p-0
        .col-12.col-xl-7.p-5
          p.mb-0 La recolección de especímenes biológicos requiere seleccionar técnicas y métodos adecuados según las características de cada grupo de organismos, su hábitat y los objetivos del muestreo. Estas técnicas permiten obtener información científica mediante procedimientos de observación, captura o recolección de muestras, considerando las medidas de bioseguridad, el bienestar animal y la normativa aplicable. A continuación, se presentan algunos de los principales métodos empleados en el estudio de la biodiversidad.

    .row.justify-content-center.align-items-stretch.mb-3
      .col-12.col-lg-10.mb-5
        .titulo-sexto.color-acento-contenido.mb-3(data-aos="flip-left")
          h5 Figura 3.
          |    Principales técnicas de recolección según grupo biológico
        figure.mb-0(data-aos="flip-left")
          img(src='@/assets/curso/tema3/img_6.svg', class="img-fluid d-none d-lg-block", alt="La figura presenta una clasificación de los principales métodos utilizados para observar, capturar y recolectar especímenes biológicos, organizados según las características de diferentes grupos de organismos. Mediante ilustraciones, nombres y breves descripciones, permite reconocer las herramientas y los procedimientos empleados en actividades de muestreo e investigación científica. Su diseño facilita la comparación visual de las técnicas y destaca la importancia de seleccionar métodos apropiados para cada grupo biológico, considerando las condiciones del entorno, la seguridad y los objetivos de la recolección.").mb-0
          img(src='@/assets/curso/tema3/img_7.svg', class="img-fluid d-block d-lg-none", alt="La figura presenta una clasificación de los principales métodos utilizados para observar, capturar y recolectar especímenes biológicos, organizados según las características de diferentes grupos de organismos. Mediante ilustraciones, nombres y breves descripciones, permite reconocer las herramientas y los procedimientos empleados en actividades de muestreo e investigación científica. Su diseño facilita la comparación visual de las técnicas y destaca la importancia de seleccionar métodos apropiados para cada grupo biológico, considerando las condiciones del entorno, la seguridad y los objetivos de la recolección.").mb-0
      .col-12.col-lg-10.mb-0
        .cajon.color-acento-contenido.py-3.px-4(data-aos="fade-right")
          p.mb-0 En todos los casos, la técnica debe seleccionarse buscando minimizar el impacto sobre las especies y los ecosistemas.

    Separador

    #t_3_2.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 3.2 Manipulación de especímenes
    .mb-0

    .row.justify-content-center.align-items-center.mb-3
      .col-12.col-lg-9.order-2.order-lg-1.mb-0
        p.mb-4(data-aos="fade-right") La manipulación comprende las actividades realizadas desde la captura u obtención del material hasta su identificación, procesamiento, preservación, almacenamiento y transporte.
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-4
          .row.justify-content-center.align-items-center.mb-0
            .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
              figure
                img(src="@/assets/curso/tema3/img_8.png", class="img-fluid")  
            .col-12.col-lg-11.mb-0(data-aos="fade-right")
              p.mb-0 Uno de los principios fundamentales es reducir el estrés y el riesgo tanto para el organismo como para el investigador. En el caso de los mamíferos, Carreño <em>et al.</em> (2026) recomiendan realizar la manipulación con precaución para reducir el estrés del animal y prevenir lesiones o exposición a agentes patógenos.
        p.mb-0(data-aos="fade-right") Una vez capturados los individuos, deben mantenerse en condiciones que permitan su adecuada identificación y manejo. En mamíferos pequeños, por ejemplo, se recomienda utilizar bolsas de tela individuales y registrar en ellas el número de red o trampa y otros datos que permitan individualizar el ejemplar.
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema3/img_9.png", class="img-fluid")

    .subtitulo-destacado.mb-5
      .subtitulo-destacado__fondo
        h4.subtitulo-destacado__texto Identificación y trazabilidad

    p.mb-5(data-aos="fade-right") La trazabilidad comienza con la asignación de un código único. Este código debe mantenerse durante todas las etapas del proceso.
    p.mb-5(data-aos="fade-right") La guía de Soto-Calderón <em>et al.</em> (2023) establece que el código de la muestra debe coincidir con el registrado en la etiqueta del espécimen, la libreta de campo y las bases de datos. Entre los datos mínimos se incluyen código, fecha, municipio, localidad, coordenadas, información taxonómica, sexo, edad, tipo de muestra, preservante y datos del colector.

    .row.justify-content-center.align-items-center.mb-5
      .col-8.col-lg-4.mb-5.mb-lg-0(data-aos="fade-up")
        figure
          img(src="@/assets/curso/tema3/img_10.png", class="img-fluid")
      .col-12.col-lg-8.mb-4.mb-lg-0
        TabsA.color-primario-vo.uno(data-aos="zoom-in-right")
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Campo")
            p.mb-0 Código único del evento de muestreo, fecha (dd/mm/aaaa), localidad (vereda, municipio, departamento), coordenadas geográficas (latitud, longitud) y altitud.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Individuo")
            p.mb-0 Taxonomía (reino, filo, clase, orden, familia, género y especie), sexo, edad o estadio, características morfológicas relevantes y estado reproductivo (si aplica).
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Muestra")
            p.mb-0 Tipo de tejido, órgano o material colectado (sangre, pelo, pluma, heces, etc.), cantidad y método de obtención.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Conservación")
            p.mb-0 Tipo de preservante o medio de conservación, temperatura de almacenamiento, volumen o concentración (si aplica).
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Transporte")
            p.mb-0 Fecha y hora de salida y llegada, condiciones de transporte (temperatura, contenedor) y responsable del transporte.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Colección")
            p.mb-0 Número de catálogo o ingreso, nombre de la colección, institución depositaria, fecha de ingreso y responsable del ingreso.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Base de datos")
            p.mb-0 Registro digital asociado (ID en la base de datos), nombre del sistema o plataforma, fecha de registro y responsable del registro.

    .subtitulo-destacado.mb-5
      .subtitulo-destacado__fondo
        h4.subtitulo-destacado__texto.ms-5 Cadena de custodia y conservación de los especímenes

    .bloque-texto-g.bloque-texto-g--inverso.color-acento-contenido.p-3.p-sm-4.p-md-5.mb-5(data-aos="zoom-in-right")
      .bloque-texto-g__img(
        :style="{'background-image': `url(${require('@/assets/curso/tema3/img_11.png')})`}"
        role="img"
      )
      .bloque-texto-g__texto.p-4
        p.mb-0 La cadena de custodia y conservación de los especímenes biológicos permite mantener su integridad, calidad y trazabilidad desde la recolección hasta su ingreso a una colección científica. Para ello, es fundamental aplicar procedimientos adecuados de identificación, manipulación, preservación, transporte y registro de la información. A continuación, se presenta una secuencia de etapas que facilita la comprensión de este proceso y destaca la importancia de documentar cada actividad para garantizar la confiabilidad y utilidad científica de las muestras.

    .bg_img_4.mb-3

      .row.justify-content-center.align-items-stretch.mb-5
        .col-12.col-lg-10.mb-0
          SlyderF.circl-arrow.mb-0(columnas="col-12 col-lg-4")
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_13.png", class="img-fluid") 
                h4.text-center Captura
                p.text-center.mb-0 Se captura el organismo siguiendo protocolos éticos y legales.
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_14.png", class="img-fluid")
                h4.text-center Identificación
                p.text-center.mb-0 Se identifica el organismo al nivel taxonómico más preciso posible.
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_15.png", class="img-fluid")
                h4.text-center Toma de muestra
                p.text-center.mb-0 Se toma la muestra requerida según el tipo de estudio y protocolo.
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_16.png", class="img-fluid")
                h4.text-center Rotulado y preservación
                p.text-center.mb-0 Se asigna el código y se aplica el método de preservación adecuado para conservar la muestra.
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_17.png", class="img-fluid")
                h4.text-center Almacenamiento temporal y transporte
                p.text-center.mb-0 Se mantiene y traslada la muestra en condiciones seguras que garanticen su integridad.
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_18.png", class="img-fluid")
                h4.text-center Recepción
                p.text-center.mb-0 Se verifica la información y el estado de la muestra al recibirla.
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_19.png", class="img-fluid")
                h4.text-center Procesamiento
                p.text-center.mb-0 La muestra se procesa según el tipo de análisis (morfológico, molecular, químico, etc.).
            .tarjeta.color-primario-vc.border.shadow.p-4.mb-0
              .row.justify-content-center.mb-0
                .col-6.mb-4
                  img(src="@/assets/curso/tema3/img_20.png", class="img-fluid")
                h4.text-center Depósito en colección
                p.text-center.mb-0 La muestra o ejemplar se deposita en la colección como respaldo científico.

    Separador

    #t_3_3.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 3.3 Muestreo biológico
    .mb-0

    .tarjeta--bg-img.color-secundario-v.rounded-3.p-0.mb-5.overflow-hidden(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0.h-100
        .col-12.col-xl-5.mb-lg-0.mb-3.p-0.align-self-stretch.d-none.d-xl-block
          figure.p-0.m-0.h-100
            img(src="@/assets/curso/tema3/img_21.png" class="img-fluid w-100 h-100 object-fit-cover").p-0
        .col-12.col-xl-7.p-5
          p.mb-0 El muestreo biológico es el conjunto de actividades mediante las cuales se seleccionan sitios, unidades de muestreo, métodos, materiales, equipos y esfuerzos de colecta para obtener información representativa sobre los organismos o muestras de interés. Su diseño debe responder al objetivo del proyecto, las características del grupo biológico, las condiciones del hábitat y el tipo de información que se pretende obtener.

    .row.justify-content-center.align-items-center.mb-3
      .col-12.col-lg-9.order-2.order-lg-1.mb-0
        p.mb-4(data-aos="fade-right") En los inventarios de biodiversidad, el diseño del muestreo debe permitir establecer una relación clara entre el universo de estudio, el sitio de muestreo, la unidad de muestreo, el esfuerzo aplicado y la variable de respuesta. El Manual de métodos para el desarrollo de inventarios de biodiversidad presenta precisamente esta relación y dedica un apartado específico a la representatividad del muestreo y la riqueza de especies (Villarreal <em>et al.</em>, 2004).
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-0(data-aos="fade-right") 
          p.mb-0 El muestreo no consiste simplemente en recolectar la mayor cantidad posible de ejemplares. Debe existir correspondencia entre la pregunta de investigación, la metodología y el esfuerzo de muestreo. Carreño <em>et al.</em> (2026) señalan, por ejemplo, que los métodos de captura de mamíferos se seleccionan de acuerdo con el grupo biológico y con el objetivo de la vigilancia o la pregunta de investigación.
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema3/img_22.png", class="img-fluid")

    .row.justify-content-center.align-items-center.mb-3
      .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
        figure
          img(src="@/assets/curso/tema3/img_23.png", class="img-fluid")
      .col-12.col-lg-11.mb-0(data-aos="fade-right")
        p.mb-0 Por esta razón, antes de iniciar una jornada de campo es necesario establecer qué se quiere conocer, qué población o comunidad se estudiará, dónde se realizará el muestreo, qué unidades serán observadas o recolectadas, qué método se utilizará, cuál será el esfuerzo requerido y cómo se registrarán y conservarán los datos y especímenes.

    Separador

    #t_3_4.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 3.4 Tipos de muestreo biológico
    .mb-0

    .bloque-texto-t.justify-content-center.align-items-center.mb-0(data-aos="zoom-in-right")
      .bloque-texto-t__img.mb-0
        img(src="@/assets/curso/tema3/img_24.png")
      .bloque-texto-t__texto.texto-largo.col-12.col-lg-10.mb-0
        p.mb-0 El muestreo biológico es un proceso técnico y científico mediante el cual se seleccionan determinados organismos, muestras o unidades de estudio para obtener información sobre la biodiversidad presente en un área. Su aplicación permite conocer la composición, distribución, abundancia y características de los diferentes grupos biológicos, sin necesidad de estudiar todos los organismos que habitan un ecosistema.

    .row.justify-content-center.align-items-center.mb-5
      .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
        figure
          img(src="@/assets/curso/tema3/img_25.png", class="img-fluid")
      .col-12.col-lg-11.mb-0(data-aos="fade-right")
        p.mb-0 La selección del tipo de muestreo depende de los objetivos de la investigación, las características de los organismos, la extensión del territorio, las condiciones ambientales y los recursos disponibles. Para obtener resultados confiables, es fundamental establecer un diseño que permita recopilar información representativa, aplicar procedimientos estandarizados y reducir las alteraciones innecesarias sobre los ecosistemas.

    .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-5(data-aos="fade-right") 
      p.mb-0 De acuerdo con la forma en que se seleccionan las unidades de estudio, los muestreos pueden organizarse en diferentes tipos. En los inventarios de biodiversidad se utilizan principalmente los diseños aleatorios, sistemáticos y estratificados, aunque también se emplean métodos dirigidos cuando existen objetivos específicos de investigación.

    br
    br
    br

    .bg_img_5.mb-3

      SlyderA(tipo="b").tarjeta.tarjeta--blanca.p-5.mb-4
        .row.justify-content-center.align-items-center
          .col-12.col-lg-4.order-2.order-lg-1.mb-0
            h4.mb-3 Muestreo aleatorio simple
            p.mb-3 Seleccionar unidades o puntos de muestreo al azar, de manera que todos tengan la misma probabilidad de ser elegidos dentro del área definida.
            p.mb-3
              strong Ejemplo de aplicación:
              |  seleccionar aleatoriamente diez puntos para estudiar la diversidad de insectos en una zona de bosque seco tropical.
          .col-12.col-lg-6.order-1.order-lg-2.mb-5.mb-lg-0
            figure
              img(src="@/assets/curso/tema3/img_27.png", class="img-fluid")
        .row.justify-content-center.align-items-center
          .col-12.col-lg-4.order-2.order-lg-1.mb-0
            h4.mb-3 Muestreo sistemático
            p.mb-3 Distribuir las unidades de muestreo siguiendo intervalos o distancias regulares, a partir de un punto inicial establecido.
            p.mb-3
              strong Ejemplo de aplicación:
              |  ubicar estaciones de observación de aves cada 200 metros a lo largo de un recorrido previamente definido.
          .col-12.col-lg-6.order-1.order-lg-2.mb-5.mb-lg-0
            figure
              img(src="@/assets/curso/tema3/img_28.png", class="img-fluid")
        .row.justify-content-center.align-items-center
          .col-12.col-lg-4.order-2.order-lg-1.mb-0
            h4.mb-3 Muestreo estratificado
            p.mb-3 Dividir el área de estudio en sectores con características ambientales diferenciadas y seleccionar unidades de muestreo dentro de cada uno.
            p.mb-3
              strong Ejemplo de aplicación:
              |  establecer parcelas de vegetación en sectores de bosque, pastizal y matorral para comparar su diversidad.
          .col-12.col-lg-6.order-1.order-lg-2.mb-5.mb-lg-0
            figure
              img(src="@/assets/curso/tema3/img_29.png", class="img-fluid")
        .row.justify-content-center.align-items-center
          .col-12.col-lg-4.order-2.order-lg-1.mb-0
            h4.mb-3 Muestreo dirigido o intencional
            p.mb-3 Seleccionar sitios específicos según criterios ecológicos, presencia probable de organismos o necesidades particulares del estudio.
            p.mb-3
              strong Ejemplo de aplicación:
              |  examinar sectores de un humedal donde se ha registrado previamente la presencia de una especie de anfibio de interés.
          .col-12.col-lg-6.order-1.order-lg-2.mb-5.mb-lg-0
            figure
              img(src="@/assets/curso/tema3/img_30.png", class="img-fluid")
        .row.justify-content-center.align-items-center
          .col-12.col-lg-4.order-2.order-lg-1.mb-0
            h4.mb-3 Muestreo por conglomerados
            p.mb-3 Dividir el territorio en grupos o unidades espaciales y seleccionar algunos para desarrollar el muestreo en su interior.
            p.mb-3
              strong Ejemplo de aplicación:
              |  seleccionar varias parcelas agrupadas por sectores de un paisaje rural para estudiar la vegetación presente.
          .col-12.col-lg-6.order-1.order-lg-2.mb-5.mb-lg-0
            figure
              img(src="@/assets/curso/tema3/img_31.png", class="img-fluid")

    br
    br

    .bg_img_6.mb-3

      Separador

      #t_3_5.titulo-segundo.color-acento-contenido
        .h2(data-aos="fade-right") 3.5 Criterios de representatividad del muestreo
      .mb-0

      .bloque-texto-g.color-secundario.p-3.p-sm-4.p-md-5.mb-5(data-aos="zoom-in-right")
        .bloque-texto-g__img(
          :style="{'background-image': `url(${require('@/assets/curso/tema3/img_32.png')})`}"
          role="img"
        )
        .bloque-texto-g__texto.p-4
          p.mb-0 La representatividad del muestreo biológico depende de diversos criterios que permiten valorar la calidad y confiabilidad de la información obtenida. Su evaluación facilita la identificación de posibles limitaciones y contribuye a seleccionar procedimientos adecuados para alcanzar los objetivos del estudio. A continuación, se presentan los principales criterios y aspectos que deben considerarse durante este proceso.

    .titulo-sexto.color-acento-contenido(data-aos="zoom-in-right")
      h5 Tabla 2.
      | Criterios de representatividad del muestreo
    .tabla-a.mb-5(data-aos="flip-left")
      table
        thead
          tr
            th.col-auto.col-lg-2 Criterio
            th.col-auto.col-lg-4 Pregunta orientadora
            th.col-auto.col-lg-6 Aspectos clave a considerar
        tbody
          tr.bg-table-01
            td.text-center
              strong Espacial
            td.text-start ¿Los sitios representan los ambientes o unidades de interés?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Cobertura de los distintos hábitats o unidades ecológicas.
                li.mb-0
                  i.lista-ul__vineta
                  | Distribución geográfica adecuada (gradientes, zonas, parches).
                li.mb-0
                  i.lista-ul__vineta
                  | Inclusión de sitios de referencia y de contraste (si aplica).
          tr.bg-table-02
            td.text-center
              strong Temporal
            td.text-start ¿El periodo de muestreo permite observar la variación esperada?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Cobertura de temporadas (seca, lluviosa, transiciones).
                li.mb-0
                  i.lista-ul__vineta
                  | Duración suficiente para capturar la variación temporal.
                li.mb-0
                  i.lista-ul__vineta
                  | Consideración de eventos fenológicos o migratorios.
          tr.bg-table-01
            td.text-center
              strong Taxonómico
            td.text-start ¿Los grupos biológicos seleccionados responden al objetivo?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Selección de grupos clave o indicadores.
                li.mb-0
                  i.lista-ul__vineta
                  | Resolución taxonómica adecuada al objetivo del estudio.
                li.mb-0
                  i.lista-ul__vineta
                  | Representación de la diversidad esperada.
          tr.bg-table-02
            td.text-center
              strong Metodológico
            td.text-start ¿La técnica permite obtener la información requerida?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | La técnica es apropiada para el grupo y el objetivo.
                li.mb-0
                  i.lista-ul__vineta
                  | Comparabilidad con otros estudios (si aplica).
                li.mb-0
                  i.lista-ul__vineta
                  | Estandarización y replicabilidad del método.
          tr.bg-table-01
            td.text-center
              strong Esfuerzo
            td.text-start ¿La cantidad de unidades y tiempo de muestreo son suficientes?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Esfuerzo proporcional al objetivo y a la heterogeneidad del área.
                li.mb-0
                  i.lista-ul__vineta
                  | Suficiencia de unidades de muestreo.
                li.mb-0
                  i.lista-ul__vineta
                  | Relación costo-beneficio del esfuerzo invertido.
          tr.bg-table-02
            td.text-center
              strong Ambiental
            td.text-start ¿Se consideran las condiciones del hábitat?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Variables ambientales relevantes medidas o registradas.
                li.mb-0
                  i.lista-ul__vineta
                  | Representación de la variabilidad ambiental del sitio.
                li.mb-0
                  i.lista-ul__vineta
                  | Estado de conservación y perturbaciones del hábitat.
          tr.bg-table-01
            td.text-center
              strong Estadístico
            td.text-start ¿El número de observaciones permite realizar el análisis previsto?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Tamaño de muestra suficiente para los análisis planeados.
                li.mb-0
                  i.lista-ul__vineta
                  | Poder estadístico adecuado.
                li.mb-0
                  i.lista-ul__vineta
                  | Consideración de la variabilidad de los datos.
          tr.bg-table-02
            td.text-center
              strong Trazabilidad
            td.text-start ¿Cada registro puede relacionarse con su sitio y momento de obtención?
            td.text-start
              ul.lista-ul.mb-0
                li.mb-0
                  i.lista-ul__vineta
                  | Registros completos y consistentes (fecha, hora, coordenadas).
                li.mb-0
                  i.lista-ul__vineta
                  | Códigos únicos y cadena de custodia documentada.
                li.mb-0
                  i.lista-ul__vineta
                  | Vinculación del dato con el espécimen o muestra física.

    .subtitulo-destacado.mb-5
      .subtitulo-destacado__fondo
        h4.subtitulo-destacado__texto Representatividad del muestreo

    .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-5(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0
        .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block
          figure
            img(src="@/assets/curso/tema3/img_34.png", class="img-fluid")  
        .col-12.col-lg-11.mb-0
          p.mb-0 La representatividad del muestreo biológico es fundamental para obtener información confiable sobre la diversidad de organismos presentes en un área de estudio. Para alcanzarla, es necesario considerar diferentes elementos que influyen en la selección de las muestras, la distribución de los sitios y la aplicación de los procedimientos de recolección. Estos aspectos permiten reducir posibles sesgos y obtener resultados acordes con los objetivos de la investigación.

    .row.justify-content-center.align-items-stretch.mb-3
      .col-12.col-lg-7.order-2.order-lg-1.mb-0
        LineaTiempoD.color-secundario-vc
          .row(numero="1" titulo="Objetivo")
            .col-12.col-lg-10
              p.mb-0 Define qué se quiere conocer y para qué.
          .row(numero="2" titulo="Universo y selección de sitios")
            .col-12.col-lg-10
              p.mb-0 Delimita el conjunto de elementos, áreas o poblaciones de interés y selecciona sitios representativos del universo.
          .row(numero="3" titulo="Unidad de muestreo")
            .col-12.col-lg-10
              p.mb-0 Elemento básico sobre el que se recolectan los datos.
          .row(numero="4" titulo="Técnica")
            .col-12.col-lg-10
              p.mb-0 Método utilizado para obtener la información de la unidad.
          .row(numero="5" titulo="Esfuerzo")
            .col-12.col-lg-10
              p.mb-0 Cantidad de tiempo, unidades o recursos invertidos.
          .row(numero="6" titulo="Datos")
            .col-12.col-lg-10
              p.mb-0 Información recolectada de forma estandarizada y trazable.
          .row(numero="7" titulo="Análisis")
            .col-12.col-lg-10
              p.mb-0 Procesamiento e interpretación de los datos obtenidos.
          .row(numero="8" titulo="Representatividad")
            .col-12.col-lg-10
              p.mb-0 El muestreo refleja adecuadamente la realidad del universo de estudio.
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema3/img_35.png", class="img-fluid")

    Separador

    #t_3_6.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 3.6 Técnicas de planeación del muestreo
    .mb-0

    .tarjeta--bg-img.color-acento-botones.rounded-3.p-0.mb-5.overflow-hidden(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0.h-100
        .col-12.col-xl-5.mb-lg-0.mb-3.p-0.align-self-stretch.d-none.d-xl-block
          figure.p-0.m-0.h-100
            img(src="@/assets/curso/tema3/img_36.png" class="img-fluid w-100 h-100 object-fit-cover").p-0
        .col-12.col-xl-7.p-5
          p.mb-0 Las técnicas de planeación del muestreo biológico son herramientas y procedimientos que permiten organizar las actividades necesarias para estudiar, observar o recolectar especímenes en un área determinada. Su aplicación facilita la definición de los objetivos, la selección de los sitios de estudio, la distribución de las unidades de muestreo, la estimación de los recursos y la programación de las actividades de campo.

    p.mb-5(data-aos="fade-right") La planeación puede organizarse por medio de un proceso que permita relacionar las decisiones científicas con las condiciones operativas del trabajo de campo.

    .row.justify-content-center.align-items-stretch.mb-3
      .col-12.col-lg-10.mb-5
        .titulo-sexto.color-acento-contenido.mb-3(data-aos="flip-left")
          h5 Figura 4.
          |    Ciclo de planeación del muestreo biológico
        figure.mb-0(data-aos="flip-left")
          img(src='@/assets/curso/tema3/img_37.svg', class="img-fluid d-none d-lg-block", alt="La figura presenta un esquema circular que ilustra el proceso de planeación y desarrollo del muestreo biológico mediante nueve etapas organizadas secuencialmente. Cada una incorpora un número, una ilustración y orientaciones que facilitan la comprensión de las actividades necesarias para obtener información confiable sobre la biodiversidad. Las flechas muestran la relación entre las etapas y su carácter continuo. En conjunto, destaca la importancia de organizar, ejecutar y verificar los procedimientos de muestreo para garantizar la calidad, representatividad y utilidad científica de los resultados obtenidos.").mb-0
          img(src='@/assets/curso/tema3/img_38.svg', class="img-fluid d-block d-lg-none", alt="La figura presenta un esquema circular que ilustra el proceso de planeación y desarrollo del muestreo biológico mediante nueve etapas organizadas secuencialmente. Cada una incorpora un número, una ilustración y orientaciones que facilitan la comprensión de las actividades necesarias para obtener información confiable sobre la biodiversidad. Las flechas muestran la relación entre las etapas y su carácter continuo. En conjunto, destaca la importancia de organizar, ejecutar y verificar los procedimientos de muestreo para garantizar la calidad, representatividad y utilidad científica de los resultados obtenidos.").mb-0

    Separador

    #t_3_7.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 3.7 Materiales e insumos de colecta
    .mb-0

    .row.justify-content-center.align-items-center.mb-5
      .col-2.col-lg-1.mb-4.py-0.px-1.mb-lg-0.d-none.d-lg-block(data-aos="fade-right")
        figure
          img(src="@/assets/curso/tema3/img_39.png", class="img-fluid")
      .col-12.col-lg-11.mb-0(data-aos="fade-right")
        p.mb-0 Los materiales e insumos corresponden a los elementos consumibles o de apoyo necesarios para realizar la toma, identificación, conservación, transporte y disposición de las muestras.

    .bloque-texto-g.bloque-texto-g--inverso.color-acento-contenido.p-3.p-sm-4.p-md-5.mb-5(data-aos="zoom-in-right")
      .bloque-texto-g__img(
        :style="{'background-image': `url(${require('@/assets/curso/tema3/img_40.png')})`}"
        role="img"
      )
      .bloque-texto-g__texto.p-4
        p.mb-0 La Guía para la colecta de muestras biológicas de especies silvestres para análisis genéticos presenta una relación de materiales que incluye tapabocas, guantes, mechero, tijeras de disección, pinzas, bisturí, recipientes para cortopunzantes, sacabocados, hisopos, bolsas herméticas, jeringas, tarjetas FTA, tubos cónicos, crioviales, alcohol, toallas, algodón, bolsas de papel, GPS, anestésico, tubos capilares, soluciones y marcadores (Soto-Calderón <em>et al.</em>, 2023).

    .row.justify-content-center.align-items-stretch.mb-5
      .col-6.col-lg-3.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema3/img_41.png", class="img-fluid")
      .col-12.col-lg-9.mb-0
        AcordionA.mb-0(tipo="b" clase-tarjeta="tarjeta color-secundario-vc")
          div(titulo="Material de bioseguridad")
            p.mb-0 Proporciona protección al personal durante la manipulación de organismos, muestras y sustancias que puedan representar riesgos biológicos o químicos. Su utilización contribuye a prevenir accidentes, disminuir la exposición a agentes peligrosos y reducir la contaminación cruzada. Entre estos elementos se encuentran guantes, mascarillas, protección ocular y productos para la higiene personal.
          div(titulo="Material de colecta")
            p.mb-0 Facilita la obtención y manipulación de especímenes biológicos, mediante herramientas e instrumentos seleccionados según las características del organismo, el procedimiento de recolección y el análisis previsto. Su uso adecuado permite minimizar daños y mantener la integridad de las muestras. Incluye pinzas, tijeras, bisturíes, hisopos, jeringas, tubos, bolsas y recipientes.
          div(titulo="Material de identificación")
            p.mb-0 Permite reconocer, codificar y documentar cada espécimen desde el momento de su recolección, relacionándolo con información sobre su procedencia, fecha, responsable y condiciones de obtención. Estos registros favorecen la organización, el seguimiento y la trazabilidad de las muestras. Se utilizan etiquetas, marcadores indelebles, lápices, fichas de identificación y formatos de campo.
          div(titulo="Material de conservación")
            p.mb-0 Ayuda a mantener las características físicas, químicas y moleculares de las muestras, reduciendo su deterioro y favoreciendo su utilización en estudios posteriores. La selección de estos elementos depende de la naturaleza del espécimen, el análisis requerido y las condiciones de preservación establecidas. Se emplean crioviales, tubos, preservantes, alcohol y soluciones específicas definidas por el protocolo.
          div(titulo="Material de transporte")
            p.mb-0 Garantiza condiciones apropiadas para movilizar los especímenes desde el lugar de recolección hasta el laboratorio o la colección biológica, procurando evitar pérdidas, derrames, contaminación o alteraciones de las muestras. Para ello, se utilizan cajas porta viales, recipientes herméticos, sistemas de refrigeración y embalajes adecuados según los requerimientos del material biológico.

    .subtitulo-destacado.mb-5
      .subtitulo-destacado__fondo
        h4.subtitulo-destacado__texto Fichas técnicas

    .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-5(data-aos="fade-right")
      .row.justify-content-center.align-items-center.mb-0
        .col-2.col-lg-1.mb-4.mb-lg-0.d-none.d-lg-block
          figure
            img(src="@/assets/curso/tema3/img_42.png", class="img-fluid")  
        .col-12.col-lg-11.mb-0
          p.mb-0 El uso adecuado de preservantes e insumos requiere conocer sus características, condiciones de preparación, almacenamiento y medidas de seguridad. Para facilitar su selección y manejo durante la recolección y conservación de especímenes biológicos, es importante identificar la información técnica que debe verificarse antes de utilizarlos. La siguiente figura presenta los principales campos que permiten organizar y consultar estos datos.

    .row.justify-content-center.align-items-stretch.mb-0
      .col-12.col-lg-10.mb-5
        .titulo-sexto.color-acento-contenido.mb-3(data-aos="flip-left")
          h5 Figura 5.
          |    Ficha técnica de insumos de colecta
        figure.mb-0(data-aos="flip-left")
          img(src='@/assets/curso/tema3/img_43.svg', class="img-fluid d-none d-lg-block", alt="La figura presenta una tabla organizada en dos columnas que permite identificar y consultar información relacionada con el manejo de preservantes e insumos utilizados en la recolección de especímenes biológicos. Su estructura incorpora diez apartados, acompañados de íconos de diferentes colores que facilitan su reconocimiento visual. Cada fila relaciona un campo de consulta con información descriptiva y ejemplos prácticos. En conjunto, la figura facilita la organización de datos técnicos y promueve el uso adecuado, seguro y responsable de estos elementos durante las actividades de muestreo biológico.").mb-0
          img(src='@/assets/curso/tema3/img_44.svg', class="img-fluid d-block d-lg-none", alt="La figura presenta una tabla organizada en dos columnas que permite identificar y consultar información relacionada con el manejo de preservantes e insumos utilizados en la recolección de especímenes biológicos. Su estructura incorpora diez apartados, acompañados de íconos de diferentes colores que facilitan su reconocimiento visual. Cada fila relaciona un campo de consulta con información descriptiva y ejemplos prácticos. En conjunto, la figura facilita la organización de datos técnicos y promueve el uso adecuado, seguro y responsable de estos elementos durante las actividades de muestreo biológico.").mb-0

    Separador

    #t_3_8.titulo-segundo.color-acento-contenido
      .h2(data-aos="fade-right") 3.8 Equipos y herramientas de colecta
    .mb-0

    .row.justify-content-center.align-items-center.mb-5
      .col-12.col-lg-9.order-2.order-lg-1.mb-0
        p.mb-4(data-aos="fade-right") Los equipos y herramientas son elementos utilizados para localizar, capturar, medir, manipular, registrar, conservar o transportar especímenes. Su selección debe responder al grupo biológico, objetivo del proyecto, ambiente, técnica de muestreo, tamaño de los organismos, condiciones de seguridad y necesidades de conservación.
        .tarjeta.tarjeta--fondo-img-01.py-3.px-4.mb-0(data-aos="fade-right") 
          p.mb-0 Por ejemplo, el muestreo de mamíferos utiliza diferentes equipos dependiendo del grupo: trampas Sherman, Tomahawk, trampas Victor y trampas de caída para pequeños mamíferos no voladores, y redes de niebla y trampas de arpa para mamíferos voladores (Carreño et al., 2026). De acuerdo a esto, los equipos y herramientas se clasifican en: 
      .col-6.col-lg-3.order-1.order-lg-2.mb-5.mb-lg-0
        figure
          img(src="@/assets/curso/tema3/img_45.png", class="img-fluid")

    .row.justify-content-center.align-items-center.mb-0
      .col-8.col-lg-4.mb-5.mb-lg-0(data-aos="fade-up")
        figure
          img(src="@/assets/curso/tema3/img_46.png", class="img-fluid")
      .col-12.col-lg-8.mb-4.mb-lg-0
        TabsA.color-primario-vo.uno(data-aos="zoom-in-right")
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Equipos de observación")
            p.mb-0 Permiten localizar, examinar y reconocer organismos en su hábitat sin necesidad de capturarlos. Facilitan la identificación preliminar y el registro de sus características y comportamientos.
            p.mb-0 Ejemplos: binoculares, lupas de campo, cámaras fotográficas y cámaras trampa.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Equipos de captura")
            p.mb-0 Facilitan la retención temporal de organismos mediante métodos seleccionados según el grupo biológico. Su utilización requiere considerar las condiciones de seguridad, el bienestar animal y los protocolos autorizados.
            p.mb-0 Ejemplos: redes entomológicas, redes de niebla, trampas Sherman, trampas Tomahawk y nasas.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Herramientas de extracción")
            p.mb-0 Se utilizan para obtener especímenes vegetales, estructuras biológicas o pequeñas muestras de tejido, procurando minimizar los daños y conservar las características necesarias para su estudio.
            p.mb-0 Ejemplos: tijeras podadoras, cortaramas, pinzas de disección, bisturíes y sacabocados de muestreo.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Equipos de medición")
            p.mb-0 Permiten determinar características físicas de los organismos y registrar variables relevantes durante el muestreo, favoreciendo la precisión y comparabilidad de la información.
            p.mb-0 Ejemplos: calibradores, cintas métricas, balanzas portátiles y termómetros.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Equipos de georreferenciación")
            p.mb-0 Facilitan la ubicación geográfica de los sitios de muestreo y el registro de información espacial relacionada con los especímenes recolectados.
            p.mb-0 Ejemplos: receptores GPS, dispositivos GNSS y tabletas con aplicaciones de cartografía.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Equipos de muestreo acuático")
            p.mb-0 Permiten obtener organismos o muestras biológicas en ríos, lagunas, humedales y otros ambientes acuáticos, utilizando procedimientos apropiados para las condiciones del lugar.
            p.mb-0 Ejemplos: redes de arrastre, atarrayas, redes de plancton, nasas y dispositivos de muestreo de agua.
          .tarjeta.color-primario-v.p-4.h-100.d-flex.flex-column.justify-content-center(titulo="Herramientas de exploración")
            p.mb-0 Apoyan la búsqueda y observación de especímenes en lugares de difícil acceso, espacios con poca iluminación o superficies que requieren una inspección cuidadosa.
            p.mb-0 Ejemplos: linternas frontales, espejos de inspección, lupas portátiles y pértigas de observación.
</template>

<script>
export default {
  name: 'Tema3',
  data: () => ({
    // variables de vue
  }),
}
</script>

<style lang="sass"></style>
