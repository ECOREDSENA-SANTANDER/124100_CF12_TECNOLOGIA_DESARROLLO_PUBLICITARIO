<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    parrafo: {
      tema: 'Comprendiendo el diseño de presupuestos y estrategias de ahorro',
      titulo: 'Completar frases',
      introduccion:
        '<b> Objetivo:</b> identificar conceptos clave relacionados con el presupuesto personal, la cultura del ahorro y la planificación financiera.',
      instruccion:
        'Complete correctamente los enunciados con la palabra que falta según los contenidos estudiados en el componente formativo.',
      imagen: require('@/assets/actividad/imagen5.png'),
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
    cuestionario: {
      tema: 'Diseño de contenidos digitales',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de los contenidos digitales, el inbound marketing, la publicidad digital y el diseño de piezas para redes sociales.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!..',
      titulo_reprobado: 'VUELVA A INTENTARLO..',
      preguntas: [
        {
          id: 1,
          texto:
            'Una empresa necesita explicar un proceso mediante textos y gráficos. ¿Qué contenido debe elaborar?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Un pódcast.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Una infografía.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Un boletín de audio.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Una conferencia en directo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            '¿Qué contenido facilita el envío periódico de información segmentada por correo electrónico?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Un GIF animado.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Una cabecera.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Un artículo de prensa.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Un boletín electrónico.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'Una marca publica regularmente información especializada para generar credibilidad. ¿Qué recurso resulta adecuado?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Un blog.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Una portada de perfil.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Un anuncio de búsqueda.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Una historia temporal.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            '¿Qué formato permite desarrollar un tema académico con mayor extensión que una entrada de blog?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Una historia.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Un GIF.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Un libro electrónico.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Una cabecera.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'Una empresa quiere ofrecer información sonora que pueda reproducirse y pausarse en cualquier momento. ¿Qué formato debe elegir?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Una infografía.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Un pódcast.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Un artículo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Una portada.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto: '¿Qué caracteriza al inbound marketing?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Atraer clientes mediante contenidos que les aporten valor.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Buscar clientes solo mediante publicidad convencional.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Concentrar la estrategia en descuentos masivos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Priorizar la difusión sin considerar los intereses del público.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Una marca publica contenidos útiles para dirigir visitantes a su sitio web. ¿Qué etapa desarrolla?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cerrar.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Convertir.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Enamorar.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Atraer.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Una empresa ofrece un libro electrónico a cambio del registro de datos del visitante. ¿Qué etapa aplica?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Seguir.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Cerrar.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Convertir.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Atraer.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            '¿Qué herramienta permite calificar el interés de un cliente potencial en finalizar una compra?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Lead scoring.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Cross selling.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Up selling.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Diseño de cabecera.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'Una tienda facilita el pago, la entrega y la asesoría al comprador. ¿Qué etapa del inbound marketing fortalece?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Atraer.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Cerrar.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Convertir.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Seguir.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            'Después de una compra, una marca ofrece beneficios para conservar al cliente. ¿Qué etapa desarrolla?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Convertir.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Atraer.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Cerrar.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Enamorar.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            '¿Qué medio digital se especializa en el alojamiento y la difusión de material audiovisual?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Snapchat.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'X.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'YouTube.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Messenger.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            'Una campaña en Facebook busca que los usuarios completen un formulario en el sitio web. ¿Qué objetivo corresponde?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Promocionar la página.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Aumentar conversiones.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Aumentar reproducciones de video.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Promocionar un evento.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'Un negocio quiere dirigir anuncios a personas ubicadas cerca de su establecimiento. ¿Qué criterio debe utilizar?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Lugar.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Educación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Intereses.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Conexiones.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            'Una empresa paga por cada mil impresiones de su anuncio. ¿Qué modalidad de cobro utiliza?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Costo por clic (CPC).',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Presupuesto diario.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Costo por mil (CPM).',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Presupuesto total.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            '¿Qué red de Google permite difundir anuncios en portales asociados y sitios como YouTube?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Red de búsqueda.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Red de mensajería.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Red de correo directo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Red de display.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            'Una academia desea impedir que búsquedas con la palabra «gratis» activen sus anuncios. ¿Qué concordancia debe emplear?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Negativa.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Amplia.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'De frase.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Exacta.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            '¿Qué característica favorece la eficacia de una página de aterrizaje?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Acumular gráficos decorativos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Utilizar textos técnicos extensos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Presentar un título directo y un diseño sencillo.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Incluir mensajes ajenos al anuncio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            'Una marca desea crear una pieza animada para Instagram mediante Illustrator. ¿Qué formato corresponde?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Imagen de perfil.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'GIF.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Cabecera.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Artículo.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'Una empresa quiere personalizar la parte superior de su perfil en X. ¿Qué pieza debe diseñar?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Una historia.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Un anuncio de búsqueda.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Una imagen para correo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Una cabecera.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del diseño de contenidos digitales.',
          mensaje_incorrecto:
            'Repase los contenidos del componente para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Continúe aplicando sus conocimientos en el diseño de contenidos digitales.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Repase los contenidos digitales, las estrategias y los medios publicitarios e intente nuevamente.',
    },
  }),
}
</script>
