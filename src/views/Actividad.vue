<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: <ActividadController :cuestionario="cuestionario"/>
      // Para parrafo usar: <ActividadController :parrafo="parrafo"/>
      #Actividad                
      <ActividadController :cuestionario="cuestionario"/>
  
  </template>

<script>
import ActividadController from '@ecored-sena/boulder-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Fundamentos para la recolección de especímenes.',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar tu comprensión y aplicación de los Fundamentos de los especímenes biológicos, la información geográfica, el muestreo, las técnicas de recolección y las medidas ambientales y de seguridad.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            '¿Qué elemento permite que un espécimen biológico conserve su valor científico para futuras investigaciones?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'El tamaño del recipiente donde se almacena.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'La relación entre el material biológico y sus datos de identificación y procedencia.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'La cantidad de fotografías decorativas de la colección.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'El nombre comercial de los instrumentos utilizados.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que la procedencia, la identificación y los registros asociados permiten interpretar científicamente cada espécimen.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 2,
          texto:
            '¿Cuál de los siguientes materiales corresponde a una muestra biológica no invasiva?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Un órgano extraído mediante disección.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Una muestra de sangre obtenida por punción.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Un tejido extraído mediante cirugía.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Una pluma desprendida encontrada en el ambiente.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Identificas que las plumas desprendidas pueden recolectarse sin capturar ni intervenir directamente al organismo.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 3,
          texto:
            '¿Qué información permite relacionar un espécimen con las condiciones del ambiente donde se encontró?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'La descripción del hábitat y la localidad de procedencia.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'El color de la caja usada en el laboratorio.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La marca de los guantes del investigador.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La fecha de compra de los recipientes.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Comprendes que el hábitat y la procedencia ecológica ayudan a interpretar la presencia del organismo en un lugar determinado.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 4,
          texto:
            'Al describir la longitud corporal de un pez con una regla, ¿qué tipo de característica se registra?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Fisiológica.', esCorrecta: false },
            { id: 'b', texto: 'Morfométrica.', esCorrecta: true },
            { id: 'c', texto: 'Taxonómica.', esCorrecta: false },
            { id: 'd', texto: 'Genética.', esCorrecta: false },
          ],
          mensaje_correcto:
            '¡Has acertado! Distingues que las características morfométricas son medidas cuantitativas obtenidas con instrumentos adecuados.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 5,
          texto:
            '¿Para qué se utiliza principalmente un Sistema de Información Geográfica (SIG) en estudios de biodiversidad?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Para fijar químicamente los tejidos recolectados.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Para organizar, analizar y representar datos vinculados con ubicaciones geográficas.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Para sustituir los permisos ambientales.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Para identificar todas las especies sin revisión taxonómica.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que un SIG permite relacionar registros biológicos con posiciones geográficas y representar su distribución.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 6,
          texto: '¿Qué se realiza al georreferenciar un sitio de recolección?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Asignar una posición espacial mediante coordenadas y un sistema de referencia.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Determinar la especie únicamente por su color.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Elegir el preservante sin consultar el protocolo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Calcular el número de personas del equipo de campo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Comprendes que la georreferenciación vincula una muestra con el lugar donde fue obtenida mediante coordenadas.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 7,
          texto:
            '¿Cuál dato corresponde a información espacial dentro de un SIG?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La observación sobre el estado físico.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'El código de laboratorio.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Las coordenadas geográficas del sitio de muestreo.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'El nombre del colector.', esCorrecta: false },
          ],
          mensaje_correcto:
            '¡Has acertado! Diferencias los datos espaciales, como las coordenadas, de los datos alfanuméricos que describen un registro.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 8,
          texto:
            'Al registrar la ubicación de un espécimen, ¿qué práctica favorece la trazabilidad geográfica?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Registrar latitud, longitud y sistema de referencia correspondiente.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Anotar solamente el nombre del grupo biológico.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Describir únicamente el color del paisaje.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Registrar coordenadas sin comprobar a qué sitio corresponden.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Identificas que la latitud, la longitud y su referencia permiten localizar e interpretar el sitio de colecta.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 9,
          texto:
            '¿Qué método permite registrar aves sin necesidad de capturarlas?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Observación directa apoyada en registros visuales o auditivos.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Extracción de tejidos obligatoria.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Aplicación de un preservante al organismo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Uso de trampas de golpe en todos los casos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que la observación directa permite documentar presencia y comportamiento mediante registros sin captura.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 10,
          texto:
            '¿Qué criterio debe orientar la selección de una técnica de recolección?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'La recolección de la mayor cantidad posible de organismos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'El grupo biológico, el objetivo del estudio, el hábitat y el menor impacto posible.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'El uso del equipo más costoso.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'La disponibilidad de un único método para todos los grupos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Comprendes que la técnica debe responder al organismo, al ambiente, al objetivo y a las medidas de bioseguridad.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 11,
          texto:
            '¿Cuál es la finalidad de asignar un código único a una muestra desde el campo?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Reemplazar todos los datos taxonómicos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Omitir la información del responsable.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Mantener la correspondencia entre muestra, etiqueta y registros durante las distintas etapas.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Evitar registrar la fecha de recolección.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que un identificador único permite seguir la muestra desde la colecta hasta su procesamiento y depósito.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 12,
          texto:
            'En un recorrido se establecen estaciones de observación cada 200 metros. ¿Qué tipo de muestreo se aplica?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Sistemático.', esCorrecta: true },
            { id: 'b', texto: 'Aleatorio simple.', esCorrecta: false },
            { id: 'c', texto: 'Dirigido por conveniencia.', esCorrecta: false },
            {
              id: 'd',
              texto: 'Por conglomerados sin intervalos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Identificas el muestreo sistemático porque las unidades se distribuyen según intervalos regulares.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 13,
          texto:
            'Si se dividen áreas de bosque, pastizal y matorral para muestrear en cada una, ¿qué diseño se emplea?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Muestreo estratificado.', esCorrecta: true },
            {
              id: 'b',
              texto:
                'Muestreo aleatorio simple sin diferenciación de ambientes.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Muestreo exclusivo por captura incidental.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Muestreo sin delimitación del universo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que la estratificación permite representar sectores con características ambientales diferenciadas.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 14,
          texto: '¿Qué expresa el esfuerzo de muestreo biológico?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'El nombre del responsable de la colecta.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Solo la distancia hasta el laboratorio.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'La cantidad de tiempo, unidades o recursos utilizados durante el muestreo.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Únicamente el número de especies ya identificadas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Distingues que el esfuerzo reúne tiempo, unidades o recursos invertidos para obtener información del universo de estudio.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 15,
          texto:
            '¿Qué acción favorece la representatividad de un muestreo en una zona ambientalmente diversa?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Elegir únicamente los lugares de acceso más sencillo.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Incluir unidades de los distintos ambientes de interés según el diseño del estudio.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Utilizar una sola técnica sin evaluar su pertinencia.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Omitir los registros de condiciones ambientales.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Comprendes que la representatividad espacial requiere considerar los hábitats o unidades ecológicas relevantes.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 16,
          texto:
            'Antes de salir al campo, ¿qué debe establecer el equipo de investigación?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Objetivos, sitios, métodos, recursos, medidas de seguridad y registros de colecta.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Solamente el color de las etiquetas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'El número definitivo de especies que encontrará.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Únicamente la fecha de entrega del informe.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que la planeación integra decisiones técnicas, logísticas, documentales y de seguridad antes de recolectar.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 17,
          texto:
            '¿Cuál es una actuación adecuada para manipular un espécimen animal durante la recolección?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Manipularlo sin identificar riesgos para el personal.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Utilizar el mismo procedimiento para todos los organismos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Aplicar técnicas que reduzcan el estrés, las lesiones y la exposición a agentes patógenos.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto:
                'Exponerlo innecesariamente a condiciones que incrementen el estrés.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Identificas que la manipulación responsable protege tanto el bienestar del organismo como la seguridad del personal.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 18,
          texto:
            '¿Qué se debe verificar antes de utilizar equipos y materiales de colecta?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Su adecuación al grupo biológico, estado, limpieza y requisitos del protocolo.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Que todos sean de la misma marca.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Que no existan fichas de registro.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Que sean los instrumentos de mayor tamaño.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que revisar los recursos antes de trabajar ayuda a evitar errores, contaminación y accidentes.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 19,
          texto:
            '¿Qué principio debe cumplirse frente a la normativa ambiental aplicable a una recolección científica?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Verificar los permisos y condiciones que correspondan antes de realizar la colecta.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Suponer que todas las capturas científicas están exentas de autorización.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Recolectar sin considerar especies ni ecosistemas sensibles.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Sustituir los requisitos legales por una etiqueta.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Comprendes que la colecta científica debe realizarse conforme a las autorizaciones, restricciones y procedimientos aplicables.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
        {
          id: 20,
          texto:
            'Ante un riesgo identificado durante una jornada de recolección, ¿qué actuación corresponde a una gestión preventiva?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Confiar exclusivamente en la experiencia de un integrante.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Evaluar el riesgo y aplicar controles, protección y protocolos adecuados antes de continuar.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Continuar sin comunicarlo ni adoptar medidas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Eliminar el registro de la situación para no interrumpir el trabajo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Has acertado! Reconoces que la seguridad exige evaluar peligros y aplicar medidas preventivas para proteger al personal y los especímenes.',
          mensaje_incorrecto:
            'Tu respuesta no es correcta. Revisa el contenido del componente formativo y vuelve a intentarlo.',
        },
      ],
      mensaje_final_aprobado:
        '¡Excelente! Has demostrado que comprendes los fundamentos de la recolección de especímenes, el muestreo, la georreferenciación y las medidas de seguridad. Continúa aplicando estos conocimientos durante tus actividades de formación.',
      mensaje_final_reprobado:
        'Aún puedes fortalecer tus conocimientos. Revisa los temas del componente formativo, identifica las preguntas que necesitas repasar y vuelve a realizar la actividad.',
    },
    parrafo: {
      tema: 'Comprendiendo el diseño de presupuestos y estrategias de ahorro',
      titulo: 'Completar frases',
      introduccion:
        '<b> Objetivo:</b> identificar conceptos clave relacionados con el presupuesto personal, la cultura del ahorro y la planificación financiera.',
      instruccion:
        'Complete correctamente los enunciados con la palabra que falta según los contenidos estudiados en el componente formativo.',
      imagen: '@/assets/actividad/imagen1.png',
      barajarPreguntas: true,
      textos: [
        {
          id: 1,
          texto:
            'El [respuesta] personal es una herramienta que permite proyectar ingresos y egresos para mantener la estabilidad económica.',
          respuesta: 'presupuesto',
        },
        {
          id: 2,
          texto:
            'La constancia en el cumplimiento del presupuesto refleja un alto nivel de [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 3,
          texto:
            'Ahorrar no es lo que sobra, sino lo que se [respuesta] guardar antes de gastar.',
          respuesta: 'planifica',
        },
        {
          id: 4,
          texto:
            'Un gasto innecesario que puede eliminarse sin afectar la calidad de vida básica se denomina gasto [respuesta].',
          respuesta: 'discrecional',
        },
        {
          id: 5,
          texto:
            'La cultura del ahorro promueve el uso responsable de los [respuesta] disponibles.',
          respuesta: 'recursos',
        },
        {
          id: 6,
          texto:
            'El estado de [respuesta] personales permite analizar la relación entre ingresos y egresos en un periodo determinado.',
          respuesta: 'resultados',
        },
        {
          id: 7,
          texto:
            'Cuando los ingresos son mayores que los egresos se generan una [respuesta] que puede destinarse al ahorro.',
          respuesta: 'utilidad',
        },
        {
          id: 8,
          texto:
            'Uno de los beneficios de ejecutar un presupuesto es la reducción del [respuesta] financiero.',
          respuesta: 'estrés',
        },
        {
          id: 9,
          texto:
            'Evitar gastos impulsivos y mantener límites presupuestales refleja [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 10,
          texto:
            'Contar con un fondo de [respuesta] permite enfrentar gastos inesperados sin afectar el presupuesto.',
          respuesta: 'emergencia',
        },
      ],
    },
  }),
}
</script>
