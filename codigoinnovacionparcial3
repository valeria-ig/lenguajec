#define _POSIX_C_SOURCE 200809L

#include <ctype.h>
#include <errno.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#ifndef _WIN32
#include <fcntl.h>
#include <sys/stat.h>
#include <unistd.h>
#ifndef O_NOFOLLOW
#define O_NOFOLLOW 0
#endif
#endif

/* ------------------------------------------------------------------------- */
/* Constantes                                                                 */
/* ------------------------------------------------------------------------- */

enum {
	MAX_TEXTO = 100,
	MAX_RESPUESTA = 500,
	MAX_TOKEN = 33,
	MAX_ENTERO = 32,
	MAX_LINEA_CSV = 1024,
	LEN_FECHA = 10,           /* AAAA-MM-DD */
	
	NUM_RIASEC = 6,
	NUM_BLOQUES = 6,
	NUM_PREGUNTAS = 29,       /* bloques narrativos 1 a 6 */
	NUM_RECUERDOS = 3,
	CAMPOS_RECUERDO = 3,      /* escena, sentimiento, titulo */
	NUM_ADAPT = 4,
	NUM_CIERRE = 5,
	
	BLOQUE_RECUERDOS = 5,
	
	EDAD_MIN = 10,
	EDAD_MAX = 99,
	EDAD_ADULTA = 18,
	EDAD_MEDIOS_JUVENIL = 14,
	GRADO_MIN = 6,
	GRADO_MAX = 11,
	SEMESTRE_MIN = 1,
	SEMESTRE_MAX = 10,
	MIN_CONTENIDO = 2,
	ESCALA_MIN = 1,
	ESCALA_MAX = 5,
	OFFSET_EDAD_COLEGIO = 4,
	EDAD_INICIO_UNIV = 15,
	SEMESTRES_POR_ANIO = 2,
	ANIO_MIN = 2000,
	ANIO_MAX = 2100,
	
	MIN_EVIDENCIA = 2,        /* coincidencias minimas para proponer un perfil */
	ADAPT_BAJO = 2,           /* puntaje 1-2: tema para conversar con el estudiante */
	VENTANA_NEGACION = 4,     /* cuantas palabras despues de "no" quedan negadas */
	UMBRAL_RIESGO_EMOCIONAL = 2
};

#define ARCHIVO_SALIDA "resultados_encuesta.txt"
#define ARCHIVO_CSV "analitica_vocacional.csv"
#define ARCHIVO_JSONL "expedientes_interoperables.jsonl"
#define NIVEL_COLEGIO 'C'
#define NIVEL_UNIVERSIDAD 'U'
#define NIVEL_NINGUNO 'N'
#define N_ELEMS(a) (sizeof(a) / sizeof((a)[0]))

/* Indices para dimensiones RIASEC (Holland) */
enum DimVocacional {
	DIM_REALISTA = 0,         /* herramientas, deporte, tecnica */
	DIM_INVESTIGADOR = 1,     /* ciencia, tecnologia, programar, analizar */
	DIM_ARTISTICO = 2,        /* arte, musica, diseno, escribir */
	DIM_SOCIAL = 3,           /* ayudar, ensenar, cuidar, escuchar */
	DIM_EMPRENDEDOR = 4,      /* liderar, negocios, vender */
	DIM_CONVENCIONAL = 5      /* datos, orden, contabilidad, administrar */
};

/* ------------------------------------------------------------------------- */
/* Tablas de contenido                                                        */
/* ------------------------------------------------------------------------- */

static const char *const NOMBRES_RIASEC[NUM_RIASEC] = {
	"Realista (Practico/Tecnico)",
		"Investigador (Cientifico/Tecnologico)",
		"Artistico (Creativo/Expresivo)",
		"Social (Ayuda/Educacion/Salud)",
		"Emprendedor (Liderazgo/Negocios)",
		"Convencional (Organizacion/Datos)"
};

static const char *const NOMBRES_CORTOS[NUM_RIASEC] = {
	"Realista", "Investigador", "Artistico", "Social", "Emprendedor", "Convencional"
};

static const char *const SUGERENCIAS_CARRERA[NUM_RIASEC] = {
	"Ingenieria Mecanica, Arquitectura, Deportes, Logistica, Mecatronica",
		"Ingenieria de Sistemas/IA, Ciencias Basicas, Medicina, Analisis de Datos",
		"Diseno Grafico/Digital, Comunicacion, Artes, Produccion Multimedia",
		"Psicologia, Enfermeria, Pedagogia, Trabajo Social, Derecho",
		"Administracion, Negocios Internacionales, Marketing, Economia",
		"Contaduria, Finanzas, Ingenieria Industrial, Gestion Documental"
};

static const char *const ENCABEZADOS[NUM_BLOQUES] = {
	"BLOQUE 1: Modelos a seguir",
		"BLOQUE 2: Consumo de medios e intereses",
		"BLOQUE 3: Historia favorita",
		"BLOQUE 4: Dicho o lema favorito",
		"BLOQUE 5: Recuerdos tempranos (antes de los 7 anos)",
		"BLOQUE 6: Materias y tiempo libre"
};

typedef struct {
	int bloque;               /* 1..NUM_BLOQUES */
	const char *texto;
	int analizar;
} Pregunta;

static const Pregunta PREGUNTAS[NUM_PREGUNTAS] = {
	{1, "1. Cuando eras mas pequeno(a), a quien admirabas mucho?\n", 0},
{1, "2. Que cualidades admirabas de esas personas o personajes?\n", 1},
	{1, "3. En que te gustaria parecerte a ellos hoy?\n", 1},
{1, "4. En que se diferencian de ti actualmente?\n", 0},
	{2, NULL, 1},
{2, "2. Cual es tu favorito y que es lo que mas te atrae de el?\n", 1},
	{2, "3. Que tipo de contenido evitas o te aburre?\n", 0},
{2, "4. Si crearas tu propio canal/proyecto, de que trataria?\n", 1},
	{3, "1. Cuentame tu historia, libro, pelicula o serie favorita:\n", 1},
{3, "2. Resume la trama en pocas frases:\n", 0},
	{3, "3. Como cambia el personaje principal del inicio al final?\n", 1},
{3, "4. Que parte se parece a algo de tu propia vida?\n", 0},
	{4, "1. Tienes alguna frase, dicho o lema que repites seguido?\n", 0},
{4, "2. Donde lo escuchaste?\n", 0},
	{4, "3. Que significa esa frase para ti?\n", 1},
{4, "4. En que momentos te ha servido o te serviria?\n", 1},
	{5, "Recuerdo 1 - Que paso? (escena breve):\n", 1},
{5, "Recuerdo 1 - Que sentiste en ese momento?:\n", 0},
	{5, "Recuerdo 1 - Titulo corto como de pelicula:\n", 0},
{5, "Recuerdo 2 - Que paso? (escena breve):\n", 1},
	{5, "Recuerdo 2 - Que sentiste en ese momento?:\n", 0},
{5, "Recuerdo 2 - Titulo corto como de pelicula:\n", 0},
	{5, "Recuerdo 3 - Que paso? (escena breve):\n", 1},
{5, "Recuerdo 3 - Que sentiste en ese momento?:\n", 0},
	{5, "Recuerdo 3 - Titulo corto como de pelicula:\n", 0},
{6, "1. Materias escolares favoritas y por que:\n", 1},
	{6, "2. Materias que menos te gustan o se te dificultan:\n", 0},
{6, "3. Actividades en tu tiempo libre:\n", 1},
	{6, "4. Habilidad en la que otros dicen que destacas:\n", 1}
};

typedef char verifica_tabla[(sizeof PREGUNTAS / sizeof PREGUNTAS[0] == NUM_PREGUNTAS) ? 1 : -1];

typedef struct {
	const char *nombre;
	const char *texto;
} ItemAdapt;

static const ItemAdapt ITEMS_ADAPT[NUM_ADAPT] = {
	{"Preocupacion por el futuro",
		"1. Que tanto piensas y planificas tu futuro academico/laboral? (1-5):\n"},
{"Control sobre las decisiones",
	"2. Que tan responsable te sientes de tus propias decisiones? (1-5):\n"},
	{"Curiosidad / exploracion",
		"3. Que tanto investigas sobre carreras, oficios o nuevas habilidades? (1-5):\n"},
{"Confianza",
	"4. Que tanta confianza tienes para superar obstaculos en tus estudios? (1-5):\n"}
};

static const char *const PREGUNTAS_CIERRE[NUM_CIERRE] = {
	"1. Autorretrato ('Yo soy alguien que...'):\n",
		"2. Problema o reto que quieres resolver en tu vida/carrera:\n",
		"3. Puentes hacia carreras u oficios elegidos POR TI:\n",
		"4. Proximo paso concreto en las proximas 2 semanas:\n",
		"5. Firma de coconstruccion (confirma que refleja tu propia voz):\n"
};

typedef struct {
	const char *patron;
	int dim;
} Termino;

static const Termino DICCIONARIO[] = {
	{"deport*", DIM_REALISTA}, {"constru*", DIM_REALISTA}, {"mecanic*", DIM_REALISTA},
	{"arregl*", DIM_REALISTA}, {"herramienta*", DIM_REALISTA}, {"fisico", DIM_REALISTA},
	{"entren*", DIM_REALISTA}, {"maquina*", DIM_REALISTA}, {"motor*", DIM_REALISTA},
	{"electric*", DIM_REALISTA}, {"cultiv*", DIM_REALISTA}, {"animales", DIM_REALISTA},
	{"carpinter*", DIM_REALISTA}, {"soldar", DIM_REALISTA}, {"futbol", DIM_REALISTA},
		
	{"ciencia*", DIM_INVESTIGADOR}, {"tecnolog*", DIM_INVESTIGADOR},
	{"programar", DIM_INVESTIGADOR}, {"programac*", DIM_INVESTIGADOR},
	{"programador*", DIM_INVESTIGADOR}, {"codigo", DIM_INVESTIGADOR},
	{"matematic*", DIM_INVESTIGADOR}, {"investig*", DIM_INVESTIGADOR},
	{"datos", DIM_INVESTIGADOR}, {"computador*", DIM_INVESTIGADOR},
	{"analiz*", DIM_INVESTIGADOR}, {"experiment*", DIM_INVESTIGADOR},
	{"laboratorio*", DIM_INVESTIGADOR}, {"quimica", DIM_INVESTIGADOR},
	{"fisica", DIM_INVESTIGADOR}, {"biolog*", DIM_INVESTIGADOR},
	{"robot*", DIM_INVESTIGADOR}, {"astronom*", DIM_INVESTIGADOR},
	{"logica", DIM_INVESTIGADOR},
		
	{"arte", DIM_ARTISTICO}, {"artes", DIM_ARTISTICO}, {"artist*", DIM_ARTISTICO},
	{"dibuj*", DIM_ARTISTICO}, {"music*", DIM_ARTISTICO}, {"escrib*", DIM_ARTISTICO},
	{"disen*", DIM_ARTISTICO}, {"creativ*", DIM_ARTISTICO}, {"pint*", DIM_ARTISTICO},
	{"guitarra", DIM_ARTISTICO}, {"cantar", DIM_ARTISTICO}, {"teatro", DIM_ARTISTICO},
	{"fotograf*", DIM_ARTISTICO}, {"video*", DIM_ARTISTICO}, {"cine", DIM_ARTISTICO},
	{"danz*", DIM_ARTISTICO}, {"bailar", DIM_ARTISTICO}, {"poesia", DIM_ARTISTICO},
	{"novela*", DIM_ARTISTICO},
		
	{"ayudar", DIM_SOCIAL}, {"ayuda", DIM_SOCIAL}, {"ensen*", DIM_SOCIAL},
	{"cuidar", DIM_SOCIAL}, {"cuidado", DIM_SOCIAL}, {"escuchar", DIM_SOCIAL},
	{"comunidad*", DIM_SOCIAL}, {"salud", DIM_SOCIAL}, {"apoyar", DIM_SOCIAL},
	{"apoyo", DIM_SOCIAL}, {"psicolog*", DIM_SOCIAL}, {"enfermer*", DIM_SOCIAL},
	{"voluntari*", DIM_SOCIAL}, {"terapia*", DIM_SOCIAL}, {"acompan*", DIM_SOCIAL},
		
	{"lider*", DIM_EMPRENDEDOR}, {"negocio*", DIM_EMPRENDEDOR}, {"vender", DIM_EMPRENDEDOR},
	{"ventas", DIM_EMPRENDEDOR}, {"empresa*", DIM_EMPRENDEDOR},
	{"emprend*", DIM_EMPRENDEDOR}, {"convencer", DIM_EMPRENDEDOR},
	{"dinero", DIM_EMPRENDEDOR}, {"dirigir", DIM_EMPRENDEDOR},
	{"marketing", DIM_EMPRENDEDOR}, {"publicidad", DIM_EMPRENDEDOR},
	{"politic*", DIM_EMPRENDEDOR},
		
	{"orden", DIM_CONVENCIONAL}, {"ordenar", DIM_CONVENCIONAL},
	{"ordenado", DIM_CONVENCIONAL}, {"organiz*", DIM_CONVENCIONAL},
	{"contabilidad", DIM_CONVENCIONAL}, {"contador*", DIM_CONVENCIONAL},
	{"numeros", DIM_CONVENCIONAL}, {"planific*", DIM_CONVENCIONAL},
	{"archiv*", DIM_CONVENCIONAL}, {"administr*", DIM_CONVENCIONAL},
	{"reglas", DIM_CONVENCIONAL}, {"detalle*", DIM_CONVENCIONAL},
	{"gestion", DIM_CONVENCIONAL}, {"calcul*", DIM_CONVENCIONAL},
	{"horarios", DIM_CONVENCIONAL}
};

/* Lexico de afecto negativo para triaje EPCD / CCT */
static const char *const LEXICO_AFECTO_NEGATIVO[] = {
	"miedo", "temor", "ansiedad", "angustia", "triste*", "soledad", "solitari*",
		"abandon*", "fracas*", "insegur*", "culpa", "llor*", "frustra*",
		"impoten*", "presion", "estres", "perdido", "perdida", "confundid*",
		"asustad*", "desesper*", "deprimid*", "deprimente", "vacio",
		"verguenza", "panico", "rechaz*", "humillad*", "agobi*"
};

/* Grafo de competencias hibridas KSAO (O*NET + recomendacion interdisciplinaria) */
typedef struct {
	int dim1;
	int dim2;
	const char *perfilHibrido;
	const char *carrerasInterdisciplinarias;
	const char *competenciasClaveKSAO;
} NodoGrafoVocacional;

static const NodoGrafoVocacional GRAFO_HIBRIDO[] = {
	{DIM_INVESTIGADOR, DIM_ARTISTICO, "Tecnologo Creativo / Disenador de Sistemas",
		"Ingenieria Multimedia, Diseno UX/UI, Arquitectura Digital, Desarrollo de Videojuegos",
		"Pensamiento computacional, prototipado visual, resolucion creativa de problemas"},
{DIM_INVESTIGADOR, DIM_SOCIAL, "Cientifico Aplicado al Bienestar Humano",
	"Medicina, Bioingenieria, Ciencia de Datos en Salud, Psicologia Experimental",
	"Empatia clinica, analisis estadistico, comunicacion cientifica"},
	{DIM_EMPRENDEDOR, DIM_INVESTIGADOR, "Innovador Tecnologico / Estratega de Datos",
		"Ingenieria Industrial, Analitica de Negocios (BI), Fintech, Gestion de Proyectos TI",
		"Toma de decisiones basada en datos, liderazgo agil, modelado economico"},
{DIM_REALISTA, DIM_INVESTIGADOR, "Ingeniero de Sistemas Fisicos y Automatizacion",
	"Mecatronica, Robotica, Ingenieria Electronica, Energias Renovables",
	"Diagnostico tecnico, modelado matematico, instrumentacion y control"},
	{DIM_SOCIAL, DIM_ARTISTICO, "Comunicador y Formador Transformacional",
		"Comunicacion Social, Pedagogia Artistica, Produccion Audiovisual Educativa",
		"Escucha activa, narrativa transmedia, facilitacion grupal"},
{DIM_EMPRENDEDOR, DIM_CONVENCIONAL, "Gestor Financiero y Estratega Organizacional",
	"Finanzas Internacionales, Administracion de Empresas, Contaduria Estrategica",
	"Planeacion financiera, liderazgo de equipos, control de riesgos"}
};

/* Micro-tareas de andamiaje (scaffolding) segun pilar CAAS mas debil */
static const char *const MICRO_TAREAS_CAAS[NUM_ADAPT] = {
	"Planifica una linea de tiempo con 3 hitos academicos para los proximos 6 meses.",
		"Identifica 2 decisiones vocacionales que dependen exclusivamente de ti esta semana.",
		"Entrevista a un profesional o revisa el plan de estudios de 2 carreras afines.",
		"Documenta 3 obstaculos academicos que ya superaste y que estrategias te funcionaron."
};

static const char *const NEGACIONES[] = {"no", "nunca", "ni", "sin", "tampoco", "jamas"};
static const char *const CORTES_NEGACION[] = {"pero", "aunque", "sino"};

/* ------------------------------------------------------------------------- */
/* Tipos                                                                      */
/* ------------------------------------------------------------------------- */

typedef struct {
	char nombreEstudiante[MAX_TEXTO];
	int edad;
	char nivel;                              /* 'C' colegio, 'U' universidad, 'N' ninguno */
	int gradoSemestre;                       /* grado (6-11) o semestre (1-10); 0 si nivel 'N' */
	char institucionEducativa[MAX_TEXTO];
	char fechaAplicacion[LEN_FECHA + 1];
	char orientador[MAX_TEXTO];
	char modalidad;                          /* 'I' o 'G' */
	int consentimiento;                      /* 1 = autorizo guardar los datos */
	
	char respuestas[NUM_PREGUNTAS][MAX_RESPUESTA];   /* bloques 1 a 6, en orden */
	int adaptabilidad[NUM_ADAPT];                    /* 1-5, cada recurso por separado */
	char cierre[NUM_CIERRE][MAX_RESPUESTA];          /* bloque 8 */
	char comentarioSintesis[MAX_RESPUESTA];          /* opinion del estudiante */
} Estudiante;

typedef struct {
	int puntajesBrutos[NUM_RIASEC];
	double puntajesPonderados[NUM_RIASEC]; /* Ponderacion por profundidad narrativa */
	double afinidadCoseno[NUM_RIASEC];     /* Normalizacion L2 (similitud de perfil) */
	int dominante;                           /* -1 si no hay evidencia suficiente */
	int secundario;                          /* -1 si no hay evidencia suficiente */
	
	/* Innovaciones V5 */
	int afectoNegativoCount;                 /* Marcadores emocionales en recuerdos */
	int indiceIndecision;                    /* 0=Baja, 1=Moderada, 2=Alta */
	int tieneHistorial;                      /* 1 si existe registro previo en CSV */
	double deltaAdaptabilidad;               /* Variacion T2 - T1 en promedio CAAS */
	int pilarMasDebil;                       /* Indice 0..3 del pilar CAAS con menor puntaje */
} AnalisisV5;

/* ------------------------------------------------------------------------- */
/* Utilidades de texto                                                        */
/* ------------------------------------------------------------------------- */

static void limpiarTexto(char *s)
{
	size_t n = 0;
	size_t i;
	size_t ini = 0;
	
	for (i = 0; s[i] != '\0'; i++) {
		unsigned char c = (unsigned char)s[i];
		s[n++] = (c < 0x20 || c == 0x7F) ? ' ' : (char)c;
	}
	s[n] = '\0';
	
	while (s[ini] == ' ') {
		ini++;
	}
	while (n > ini && s[n - 1] == ' ') {
		n--;
	}
	memmove(s, s + ini, n - ini);
	s[n - ini] = '\0';
}

static int esContinuacionUtf8(unsigned char c)
{
	return (c & 0xC0) == 0x80;
}

static void repararFinal(char *s)
{
	size_t n = strlen(s);
	size_t k = n;
	
	while (k > 0 && ((unsigned char)s[k - 1] & 0xC0) == 0x80) {
		k--;
	}
	if (k > 0) {
		unsigned char inicio = (unsigned char)s[k - 1];
		size_t esperados = (inicio >= 0xF0) ? 4 : (inicio >= 0xE0) ? 3 : (inicio >= 0xC2) ? 2 : 1;
		
		if (esperados > 1 && n - (k - 1) < esperados) {
			s[k - 1] = '\0';
		}
	}
}

static char letraUtf8(unsigned char segundo)
{
	switch (segundo) {
	case 0xA1: case 0x81: return 'a';
	case 0xA9: case 0x89: return 'e';
	case 0xAD: case 0x8D: return 'i';
	case 0xB3: case 0x93: return 'o';
	case 0xBA: case 0x9A: case 0xBC: case 0x9C: return 'u';
	case 0xB1: case 0x91: return 'n';
	default: return ' ';
	}
}

static char letraByteSimple(unsigned char c)
{
	switch (c) {
	case 0xA0: case 0xB5: case 0xE1: case 0xC1: return 'a';
	case 0x82: case 0x90: case 0xE9: case 0xC9: return 'e';
	case 0xA1: case 0xD6: case 0xED: case 0xCD: return 'i';
	case 0xA2: case 0xE0: case 0xF3: case 0xD3: return 'o';
	case 0xA3: case 0x81: case 0x9A: case 0xFA: case 0xDA:
	case 0xFC: case 0xDC: return 'u';
	case 0xA4: case 0xA5: case 0xF1: case 0xD1: return 'n';
	default: return ' ';
	}
}

static void normalizar(const char *src, char *dst, size_t cap)
{
	size_t i;
	size_t j = 0;
	
	for (i = 0; src[i] != '\0' && j + 1 < cap; i++) {
		unsigned char c = (unsigned char)src[i];
		if (c < 0x80) {
			dst[j++] = isalnum(c) ? (char)tolower(c) : ' ';
		} else if (c >= 0xC2 && esContinuacionUtf8((unsigned char)src[i + 1])) {
			if (c == 0xC3) {
				dst[j++] = letraUtf8((unsigned char)src[i + 1]);
				i++;
			} else {
				dst[j++] = ' ';
				while (esContinuacionUtf8((unsigned char)src[i + 1])) {
					i++;
				}
			}
		} else {
			dst[j++] = letraByteSimple(c);
		}
	}
	dst[j] = '\0';
}

static const char *nombreNivel(char nivel)
{
	switch (nivel) {
	case NIVEL_COLEGIO:      return "Colegio";
	case NIVEL_UNIVERSIDAD:  return "Universidad";
	default:                 return "Ninguno";
	}
}

static void describirNivel(const Estudiante *e, char *dst, size_t cap)
{
	if (e->nivel == NIVEL_COLEGIO) {
		snprintf(dst, cap, "Colegio, grado %d", e->gradoSemestre);
	} else if (e->nivel == NIVEL_UNIVERSIDAD) {
		snprintf(dst, cap, "Universidad, semestre %d", e->gradoSemestre);
	} else {
		snprintf(dst, cap, "No estudia actualmente");
	}
}

/* ------------------------------------------------------------------------- */
/* Entrada de datos                                                           */
/* ------------------------------------------------------------------------- */

static int leerTexto(const char *prompt, char *dest, size_t tam)
{
	size_t len;
	int truncada = 0;
	
	printf("%s", prompt);
	if (prompt[0] != '\0' && prompt[strlen(prompt) - 1] != '\n') {
		putchar('\n');   /* la respuesta siempre se escribe debajo de la pregunta */
	}
	fflush(stdout);
	if (fgets(dest, (int)tam, stdin) == NULL) {
		dest[0] = '\0';
		return 0;
	}
	len = strlen(dest);
	if (len > 0 && dest[len - 1] == '\n') {
		dest[len - 1] = '\0';
	} else if (len == tam - 1) {
		int c = getchar();
		while (c != '\n' && c != EOF) {
			truncada = 1;
			c = getchar();
		}
	}
	if (truncada) {
		repararFinal(dest);
		printf("Aviso: la entrada era demasiado larga y se recorto a %d caracteres.\n",
			   (int)(tam - 1));
	}
	limpiarTexto(dest);
	return 1;
}

static int tieneContenido(const char *s)
{
	int n = 0;
	for (; *s != '\0'; s++) {
		unsigned char c = (unsigned char)*s;
		if (isalnum(c) || (c >= 0x80 && !esContinuacionUtf8(c))) {
			n++;
		}
	}
	return n >= MIN_CONTENIDO;
}

static int leerObligatorio(const char *prompt, char *dest, size_t tam)
{
	for (;;) {
		if (!leerTexto(prompt, dest, tam)) {
			return 0;
		}
		if (tieneContenido(dest)) {
			return 1;
		}
		printf("Esta pregunta no puede quedar vacia. Escribe una respuesta "
			   "(minimo %d letras o numeros).\n", MIN_CONTENIDO);
	}
}

static int tieneLetras(const char *s)
{
	int n = 0;
	for (; *s != '\0'; s++) {
		unsigned char c = (unsigned char)*s;
		if (isalpha(c) || (c >= 0x80 && !esContinuacionUtf8(c))) {
			n++;
		}
	}
	return n >= MIN_CONTENIDO;
}

static int leerNombre(const char *prompt, char *dest, size_t tam)
{
	for (;;) {
		if (!leerObligatorio(prompt, dest, tam)) {
			return 0;
		}
		if (tieneLetras(dest)) {
			return 1;
		}
		printf("Escribe un nombre con letras (minimo %d).\n", MIN_CONTENIDO);
	}
}

static int leerEntero(const char *prompt, int min, int max, int *valor)
{
	char buffer[MAX_ENTERO];
	
	for (;;) {
		char *fin = NULL;
		long v;
		
		if (!leerTexto(prompt, buffer, sizeof buffer)) {
			return 0;
		}
		errno = 0;
		v = strtol(buffer, &fin, 10);
		if (buffer[0] != '\0' && fin != buffer && *fin == '\0' && errno != ERANGE
			&& v >= min && v <= max) {
			*valor = (int)v;
			return 1;
		}
		printf("Entrada invalida. Ingrese un numero entre %d y %d.\n", min, max);
	}
}

static int leerSiNo(const char *prompt, int *respuesta)
{
	char buffer[MAX_ENTERO];
	char norm[MAX_ENTERO];
	
	for (;;) {
		if (!leerTexto(prompt, buffer, sizeof buffer)) {
			return 0;
		}
		normalizar(buffer, norm, sizeof norm);
		if (strcmp(norm, "s") == 0 || strcmp(norm, "si") == 0) {
			*respuesta = 1;
			return 1;
		}
		if (strcmp(norm, "n") == 0 || strcmp(norm, "no") == 0) {
			*respuesta = 0;
			return 1;
		}
		printf("Entrada invalida. Escriba S o N.\n");
	}
}

static int leerModalidad(char *modalidad)
{
	char buffer[MAX_ENTERO];
	char norm[MAX_ENTERO];
	
	for (;;) {
		if (!leerTexto("Modalidad (I = Individual, G = Grupal):\n", buffer, sizeof buffer)) {
			return 0;
		}
		normalizar(buffer, norm, sizeof norm);
		if (strcmp(norm, "i") == 0 || strcmp(norm, "individual") == 0) {
			*modalidad = 'I';
			return 1;
		}
		if (strcmp(norm, "g") == 0 || strcmp(norm, "grupal") == 0) {
			*modalidad = 'G';
			return 1;
		}
		printf("Entrada invalida. Escriba I o G.\n");
	}
}

static int esBisiesto(int anio)
{
	return (anio % 4 == 0 && anio % 100 != 0) || anio % 400 == 0;
}

static int esFechaValida(const char *f)
{
	static const int DIAS[12] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
	int i, anio, mes, dia, maximo;
	
	if (strlen(f) != LEN_FECHA || f[4] != '-' || f[7] != '-') {
		return 0;
	}
	for (i = 0; i < LEN_FECHA; i++) {
		if (i != 4 && i != 7 && !isdigit((unsigned char)f[i])) {
			return 0;
		}
	}
	anio = (f[0] - '0') * 1000 + (f[1] - '0') * 100 + (f[2] - '0') * 10 + (f[3] - '0');
	mes = (f[5] - '0') * 10 + (f[6] - '0');
	dia = (f[8] - '0') * 10 + (f[9] - '0');
	if (anio < ANIO_MIN || anio > ANIO_MAX || mes < 1 || mes > 12 || dia < 1) {
		return 0;
	}
	maximo = DIAS[mes - 1] + ((mes == 2 && esBisiesto(anio)) ? 1 : 0);
	return dia <= maximo;
}

static int esFechaFutura(const char *f)
{
	time_t ahora = time(NULL);
	const struct tm *t = localtime(&ahora);
	char hoy[64];
	
	if (t == NULL) {
		return 0;
	}
	snprintf(hoy, sizeof hoy, "%04d-%02d-%02d", t->tm_year + 1900, t->tm_mon + 1, t->tm_mday);
	return strcmp(f, hoy) > 0;
}

static int leerFecha(char *dest, size_t tam)
{
	char buffer[MAX_ENTERO];
	
	for (;;) {
		if (!leerObligatorio("Fecha de aplicacion (AAAA-MM-DD):\n", buffer, sizeof buffer)) {
			return 0;
		}
		if (!esFechaValida(buffer)) {
			printf("Fecha invalida. Use el formato AAAA-MM-DD (por ejemplo 2026-11-28).\n");
		} else if (esFechaFutura(buffer)) {
			printf("La fecha no puede ser posterior a hoy.\n");
		} else {
			snprintf(dest, tam, "%s", buffer);
			return 1;
		}
	}
}

/* ------------------------------------------------------------------------- */
/* Captura de la entrevista                                                   */
/* ------------------------------------------------------------------------- */

static int primeraDelBloque(int bloque)
{
	int i;
	for (i = 0; i < NUM_PREGUNTAS; i++) {
		if (PREGUNTAS[i].bloque == bloque) {
			return i;
		}
	}
	return 0;
}

static const char *obtenerPromptMedios(int edad)
{
	if (edad < EDAD_MEDIOS_JUVENIL) {
		return "1. Que videojuegos, canales de YouTube, series animadas o TikToks\n"
			"   ves mas seguido con tus amigos o en casa?\n";
	}
	return "1. Que programas, canales de YouTube, podcasts, cuentas profesionales\n"
		"   o comunidades digitales sigues con mayor frecuencia?\n";
}

static const char *textoPregunta(int i, int edad)
{
	return (PREGUNTAS[i].texto != NULL) ? PREGUNTAS[i].texto : obtenerPromptMedios(edad);
}

static void mostrarInstrucciones(void)
{
	printf("\nINSTRUCCIONES PARA EL ESTUDIANTE\n"
		   " - Responde con tus propias palabras; no hay respuestas buenas ni malas.\n"
		   " - Todas las preguntas se responden: no se puede dejar una en blanco con Enter.\n"
		   "   Si no recuerdas algo, escribe una respuesta breve (por ejemplo: no lo recuerdo).\n"
		   " - Esto NO es un examen ni un diagnostico: es un insumo para conversar con\n"
		   "   tu orientador(a). Las decisiones las tomas tu.\n"
		   " - Cada respuesta puede tener hasta %d caracteres.\n", MAX_RESPUESTA - 1);
}

static int pedirConsentimiento(Estudiante *e)
{
	printf("\nPROTECCION DE DATOS (Ley 1581 de 2012)\n"
		   "Se guardaran tus respuestas completas en archivos de la institucion.\n");
	if (e->edad < EDAD_ADULTA) {
		printf("Como eres menor de edad, se necesita la autorizacion de tu representante legal.\n");
		return leerSiNo("Tu representante legal autoriza guardar estos datos? (S/N):\n",
						&e->consentimiento);
	}
	return leerSiNo("Autorizas guardar estos datos? (S/N):\n", &e->consentimiento);
}

static int leerNivelEducativo(Estudiante *e)
{
	char prompt[96];
	int opcion;
	
	printf("\nNivel educativo actual:\n"
		   "  1. Colegio\n"
		   "  2. Universidad\n"
		   "  3. Ninguno (no estudia actualmente)\n");
	if (!leerEntero("Elija una opcion (1-3):\n", 1, 3, &opcion)) {
		return 0;
	}
	switch (opcion) {
	case 1:
		e->nivel = NIVEL_COLEGIO;
		snprintf(prompt, sizeof prompt, "En que grado del colegio esta? (%d-%d):\n",
				 GRADO_MIN, GRADO_MAX);
		return leerEntero(prompt, GRADO_MIN, GRADO_MAX, &e->gradoSemestre);
	case 2:
		e->nivel = NIVEL_UNIVERSIDAD;
		snprintf(prompt, sizeof prompt, "En que semestre de la universidad esta? (%d-%d):\n",
				 SEMESTRE_MIN, SEMESTRE_MAX);
		return leerEntero(prompt, SEMESTRE_MIN, SEMESTRE_MAX, &e->gradoSemestre);
	default:
		e->nivel = NIVEL_NINGUNO;
		e->gradoSemestre = 0;
		return 1;
	}
}

static int edadMinimaEsperada(const Estudiante *e)
{
	if (e->nivel == NIVEL_COLEGIO) {
		return e->gradoSemestre + OFFSET_EDAD_COLEGIO;
	}
	if (e->nivel == NIVEL_UNIVERSIDAD) {
		return EDAD_INICIO_UNIV + (e->gradoSemestre - 1) / SEMESTRES_POR_ANIO;
	}
	return 0;
}

static int capturarEdadYNivel(Estudiante *e)
{
	for (;;) {
		char desc[64];
		int correcto = 0;
		
		if (!leerEntero("Ingrese la edad (10-99):\n", EDAD_MIN, EDAD_MAX, &e->edad)
			|| !leerNivelEducativo(e)) {
			return 0;
		}
			if (e->edad >= edadMinimaEsperada(e)) {
				return 1;
			}
			describirNivel(e, desc, sizeof desc);
			printf("La edad (%d) parece muy baja para: %s.\n", e->edad, desc);
			if (!leerSiNo("Son correctos estos datos? (S/N):\n", &correcto)) {
				return 0;
			}
			if (correcto) {
				return 1;
			}
			printf("Volvamos a ingresar la edad y el nivel educativo.\n");
	}
}

static int capturarDatosBasicos(Estudiante *e)
{
	const char *promptInstitucion;
	
	if (!leerNombre("Ingrese el nombre del estudiante:\n", e->nombreEstudiante,
					sizeof e->nombreEstudiante)
		|| !capturarEdadYNivel(e)) {
		return 0;
	}
		promptInstitucion = (e->nivel == NIVEL_NINGUNO)
							   ? "Institucion u organizacion donde se realiza la orientacion:\n"
							   : "Institucion educativa:\n";
		return leerObligatorio(promptInstitucion, e->institucionEducativa,
							   sizeof e->institucionEducativa)
			&& leerFecha(e->fechaAplicacion, sizeof e->fechaAplicacion)
			&& leerNombre("Nombre del orientador:\n", e->orientador, sizeof e->orientador)
			&& leerModalidad(&e->modalidad)
			&& pedirConsentimiento(e);
}

static int capturarBloque(Estudiante *e, int bloque)
{
	int i;
	
	printf("\n--- %s ---\n", ENCABEZADOS[bloque - 1]);
	for (i = 0; i < NUM_PREGUNTAS; i++) {
		if (PREGUNTAS[i].bloque == bloque
			&& !leerObligatorio(textoPregunta(i, e->edad), e->respuestas[i],
								sizeof e->respuestas[i])) {
			return 0;
		}
	}
	return 1;
}

static int capturarBloquesNarrativos(Estudiante *e)
{
	int bloque;
	
	for (bloque = 1; bloque <= NUM_BLOQUES; bloque++) {
		if (!capturarBloque(e, bloque)) {
			return 0;
		}
	}
	return 1;
}

static int evaluarAdaptabilidadCarrera(Estudiante *e)
{
	int i;
	
	printf("\n--- BLOQUE 7: Escala breve de adaptabilidad (1=Nada, 5=Mucho) ---\n");
	for (i = 0; i < NUM_ADAPT; i++) {
		if (!leerEntero(ITEMS_ADAPT[i].texto, ESCALA_MIN, ESCALA_MAX, &e->adaptabilidad[i])) {
			return 0;
		}
	}
	return 1;
}

static int capturarCierre(Estudiante *e)
{
	int i;
	
	printf("\n--- BLOQUE 8: Cierre y coconstruccion (tu voz) ---\n");
	for (i = 0; i < NUM_CIERRE; i++) {
		if (!leerObligatorio(PREGUNTAS_CIERRE[i], e->cierre[i], sizeof e->cierre[i])) {
			return 0;
		}
	}
	return 1;
}

/* ------------------------------------------------------------------------- */
/* Motor Analitico V5 (Ponderacion CCI + Coseno + Riesgo EPCD + Longitudinal)  */
/* ------------------------------------------------------------------------- */

static int coincide(const char *token, const char *patron)
{
	size_t n = strlen(patron);
	
	if (n > 0 && patron[n - 1] == '*') {
		return strncmp(token, patron, n - 1) == 0;
	}
	return strcmp(token, patron) == 0;
}

static int estaEnLista(const char *token, const char *const *lista, size_t n)
{
	size_t i;
	for (i = 0; i < n; i++) {
		if (strcmp(token, lista[i]) == 0) {
			return 1;
		}
	}
	return 0;
}

/* Siguiente palabra de un texto normalizado; devuelve 0 si ya no hay mas. */
static int siguienteToken(const char *norm, size_t *pos, char *token, size_t cap)
{
	size_t n = 0;
	
	while (norm[*pos] == ' ') {
		(*pos)++;
	}
	while (norm[*pos] != '\0' && norm[*pos] != ' ') {
		if (n + 1 < cap) {
			token[n++] = norm[*pos];
		}
		(*pos)++;
	}
	token[n] = '\0';
	return n > 0;
}

/* Cuenta marcadores de afecto negativo ignorando los negados ("no senti miedo"). */
static int contarAfecto(const char *norm)
{
	char token[MAX_TOKEN];
	int desdeNegacion = VENTANA_NEGACION + 1;
	int total = 0;
	size_t pos = 0;
	size_t t;
	
	while (siguienteToken(norm, &pos, token, sizeof token)) {
		if (estaEnLista(token, NEGACIONES, N_ELEMS(NEGACIONES))) {
			desdeNegacion = 0;
		} else if (estaEnLista(token, CORTES_NEGACION, N_ELEMS(CORTES_NEGACION))) {
			desdeNegacion = VENTANA_NEGACION + 1;
		} else if (desdeNegacion <= VENTANA_NEGACION) {
			desdeNegacion++;
		} else {
			for (t = 0; t < N_ELEMS(LEXICO_AFECTO_NEGATIVO); t++) {
				if (coincide(token, LEXICO_AFECTO_NEGATIVO[t])) {
					total++;
					break;
				}
			}
		}
	}
	return total;
}

static void contarCoincidencias(const char *norm, int puntajes[NUM_RIASEC])
{
	char token[MAX_TOKEN];
	int desdeNegacion = VENTANA_NEGACION + 1;
	size_t pos = 0;
	
	while (norm[pos] != '\0') {
		size_t n = 0;
		size_t t;
		
		while (norm[pos] == ' ') {
			pos++;
		}
		while (norm[pos] != '\0' && norm[pos] != ' ') {
			if (n + 1 < sizeof token) {
				token[n++] = norm[pos];
			}
			pos++;
		}
		token[n] = '\0';
		if (n == 0) {
			break;
		}
		
		if (estaEnLista(token, NEGACIONES, N_ELEMS(NEGACIONES))) {
			desdeNegacion = 0;
		} else if (estaEnLista(token, CORTES_NEGACION, N_ELEMS(CORTES_NEGACION))) {
			desdeNegacion = VENTANA_NEGACION + 1;
		} else if (desdeNegacion <= VENTANA_NEGACION) {
			desdeNegacion++;
		} else {
			for (t = 0; t < N_ELEMS(DICCIONARIO); t++) {
				if (coincide(token, DICCIONARIO[t].patron)) {
					puntajes[DICCIONARIO[t].dim]++;
					break;
				}
			}
		}
	}
}

/* Innovacion 1: Ponderacion narrativa diferencial segun profundidad teorica CCI */
static double pesoPorBloque(int bloque)
{
	switch (bloque) {
	case 4: /* Lema de vida */
	case 5: /* Recuerdos tempranos */
		return 2.0;
	case 1: /* Modelos a seguir */
	case 3: /* Historia favorita */
		return 1.5;
	default: /* Medios y materias */
		return 1.0;
	}
}

static int elegirMayorPonderado(const int brutos[NUM_RIASEC],
								const double ponderados[NUM_RIASEC],
								int excluir)
{
	int mejor = -1;
	int d;
	
	for (d = 0; d < NUM_RIASEC; d++) {
		if (d != excluir && brutos[d] >= MIN_EVIDENCIA
			&& (mejor < 0 || ponderados[d] > ponderados[mejor])) {
			mejor = d;
		}
	}
	return mejor;
}

static void calcularVectorVocacionalPonderado(const Estudiante *e, AnalisisV5 *a)
{
	char norm[MAX_RESPUESTA];
	int tempPuntajes[NUM_RIASEC];
	double sumaCuadrados = 0.0;
	double norma;
	int i, d;
	
	for (i = 0; i < NUM_PREGUNTAS; i++) {
		double w;
		if (!PREGUNTAS[i].analizar) {
			continue;
		}
		memset(tempPuntajes, 0, sizeof tempPuntajes);
		normalizar(e->respuestas[i], norm, sizeof norm);
		contarCoincidencias(norm, tempPuntajes);
		
		w = pesoPorBloque(PREGUNTAS[i].bloque);
		for (d = 0; d < NUM_RIASEC; d++) {
			a->puntajesBrutos[d] += tempPuntajes[d];
			a->puntajesPonderados[d] += (double)tempPuntajes[d] * w;
		}
	}
	
	for (d = 0; d < NUM_RIASEC; d++) {
		sumaCuadrados += a->puntajesPonderados[d] * a->puntajesPonderados[d];
	}
	
	norma = sqrt(sumaCuadrados);
	for (d = 0; d < NUM_RIASEC; d++) {
		a->afinidadCoseno[d] = (norma > 0.0) ? (a->puntajesPonderados[d] / norma) : 0.0;
	}
	
	a->dominante = elegirMayorPonderado(a->puntajesBrutos, a->puntajesPonderados, -1);
	a->secundario = (a->dominante < 0)
		? -1
		: elegirMayorPonderado(a->puntajesBrutos, a->puntajesPonderados, a->dominante);
}

/* Innovacion 2: Triaje lexico de afecto negativo e indice de indecisibilidad (EPCD) */
static void evaluarRiesgoEmocionalEIndecision(const Estudiante *e, AnalisisV5 *a)
{
	char norm[MAX_RESPUESTA];
	int baseRecuerdos = primeraDelBloque(BLOQUE_RECUERDOS);
	int adaptBajos = 0;
	int r, i;
	
	a->afectoNegativoCount = 0;
	
	for (r = 0; r < NUM_RECUERDOS; r++) {
		const char *sentir = e->respuestas[baseRecuerdos + r * CAMPOS_RECUERDO + 1];
		
		normalizar(sentir, norm, sizeof norm);
		a->afectoNegativoCount += contarAfecto(norm);
	}
	
	a->pilarMasDebil = 0;
	for (i = 0; i < NUM_ADAPT; i++) {
		if (e->adaptabilidad[i] <= ADAPT_BAJO) {
			adaptBajos++;
		}
		if (e->adaptabilidad[i] < e->adaptabilidad[a->pilarMasDebil]) {
			a->pilarMasDebil = i;
		}
	}
	
	if (a->afectoNegativoCount >= UMBRAL_RIESGO_EMOCIONAL && adaptBajos >= 2) {
		a->indiceIndecision = 2; /* Alto */
	} else if (a->afectoNegativoCount >= 1 || adaptBajos >= 2) {
		a->indiceIndecision = 1; /* Moderado */
	} else {
		a->indiceIndecision = 0; /* Bajo */
	}
}

/* Arma ,"nombre", tal como lo escribe el CSV (comillas duplicadas y prefijo ' si empieza
* por = + - @), para encontrar al mismo estudiante en sesiones anteriores. */
static void formatearCampoCsv(char *dst, size_t cap, const char *s)
{
	size_t j = 0;
	
	if (cap < 4) {
		return;
	}
	dst[j++] = ',';
	dst[j++] = '"';
	if (s[0] == '=' || s[0] == '+' || s[0] == '-' || s[0] == '@') {
		dst[j++] = '\'';
	}
	for (; *s != '\0' && j + 5 < cap; s++) {
		if (*s == '"') {
			dst[j++] = '"';
		}
		dst[j++] = *s;
	}
	dst[j++] = '"';
	dst[j++] = ',';
	dst[j] = '\0';
}

/* Innovacion 4: Motor longitudinal T1 -> T2 sobre analitica_vocacional.csv */
static void analizarEvolucionLongitudinal(const Estudiante *e, AnalisisV5 *a)
{
	FILE *f = fopen(ARCHIVO_CSV, "r");
	char linea[MAX_LINEA_CSV];
	char nombreBuscado[2 * MAX_TEXTO + 8];
	int prevAdapt[NUM_ADAPT] = {0};
	int encontrado = 0;
	
	a->tieneHistorial = 0;
	a->deltaAdaptabilidad = 0.0;
	
	if (f == NULL) {
		return;
	}
	
	formatearCampoCsv(nombreBuscado, sizeof nombreBuscado, e->nombreEstudiante);
	
	while (fgets(linea, sizeof linea, f) != NULL) {
		if (strstr(linea, nombreBuscado) != NULL) {
			size_t len = strlen(linea);
			char *p4;
			if (len > 0 && linea[len - 1] == '\n') {
				linea[len - 1] = '\0';
			}
			p4 = strrchr(linea, ',');
			if (p4 != NULL) {
				char *p3;
				*p4 = '\0';
				p3 = strrchr(linea, ',');
				if (p3 != NULL) {
					char *p2;
					*p3 = '\0';
					p2 = strrchr(linea, ',');
					if (p2 != NULL) {
						char *p1;
						*p2 = '\0';
						p1 = strrchr(linea, ',');
						if (p1 != NULL) {
							int c0, c1, c2, c3;
							if (sscanf(p1 + 1, "%d", &c0) == 1
								&& sscanf(p2 + 1, "%d", &c1) == 1
								&& sscanf(p3 + 1, "%d", &c2) == 1
								&& sscanf(p4 + 1, "%d", &c3) == 1) {
								prevAdapt[0] = c0;
								prevAdapt[1] = c1;
								prevAdapt[2] = c2;
								prevAdapt[3] = c3;
								encontrado = 1;
							}
						}
					}
				}
			}
		}
	}
	fclose(f);
	
	if (encontrado) {
		double sumaPrev = 0.0;
		double sumaAct = 0.0;
		int i;
		for (i = 0; i < NUM_ADAPT; i++) {
			sumaPrev += prevAdapt[i];
			sumaAct += e->adaptabilidad[i];
		}
		a->tieneHistorial = 1;
		a->deltaAdaptabilidad = (sumaAct - sumaPrev) / (double)NUM_ADAPT;
	}
}

static void ejecutarAnalisisIntegralV5(const Estudiante *e, AnalisisV5 *a)
{
	memset(a, 0, sizeof *a);
	calcularVectorVocacionalPonderado(e, a);
	evaluarRiesgoEmocionalEIndecision(e, a);
	analizarEvolucionLongitudinal(e, a);
}

/* ------------------------------------------------------------------------- */
/* Pantalla: sintesis (estudiante) y panel (orientador)                       */
/* ------------------------------------------------------------------------- */

/* Innovacion 3: Recomendador hibrido interdisciplinario KSAO */
static void recomendarRutaHibrida(const AnalisisV5 *a)
{
	size_t i;
	
	if (a->dominante < 0) {
		return;
	}
	
	for (i = 0; i < N_ELEMS(GRAFO_HIBRIDO); i++) {
		int matchDirecto = (GRAFO_HIBRIDO[i].dim1 == a->dominante
							&& GRAFO_HIBRIDO[i].dim2 == a->secundario);
		int matchInverso = (GRAFO_HIBRIDO[i].dim2 == a->dominante
							&& GRAFO_HIBRIDO[i].dim1 == a->secundario);
		
		if (matchDirecto || matchInverso) {
			printf("   - Arquetipo Hibrido Detectado : %s\n", GRAFO_HIBRIDO[i].perfilHibrido);
			printf("   - Rutas Interdisciplinarias   : %s\n",
				   GRAFO_HIBRIDO[i].carrerasInterdisciplinarias);
			printf("   - Competencias KSAO a potenciar: %s\n",
				   GRAFO_HIBRIDO[i].competenciasClaveKSAO);
			return;
		}
	}
	printf("   - Campos para explorar (solo ideas): %s\n", SUGERENCIAS_CARRERA[a->dominante]);
}

static void mostrarSintesis(const Estudiante *e, const AnalisisV5 *a)
{
	int i;
	
	printf("\n====================================================================\n");
	printf("SINTESIS PRELIMINAR V5 (insumo para el dialogo, NO es un veredicto)\n");
	printf("====================================================================\n");
	printf("Hipotesis ponderada segun la profundidad narrativa de tus respuestas.\n\n");
	
	printf("1. Patron vocacional (RIASEC) y afinidad vectorial:\n");
	if (a->dominante < 0) {
		printf("   - Sin evidencia suficiente: las respuestas no bastan para\n"
			   "     proponer un perfil.\n");
	} else {
		printf("   - Perfil principal : %s (peso %.1f | afinidad %.0f%%)\n",
			   NOMBRES_RIASEC[a->dominante],
			   a->puntajesPonderados[a->dominante],
			   a->afinidadCoseno[a->dominante] * 100.0);
		if (a->secundario >= 0) {
			printf("   - Perfil secundario: %s (peso %.1f | afinidad %.0f%%)\n",
				   NOMBRES_RIASEC[a->secundario],
				   a->puntajesPonderados[a->secundario],
				   a->afinidadCoseno[a->secundario] * 100.0);
		}
		recomendarRutaHibrida(a);
	}
	
	printf("\n2. Tus respuestas de adaptabilidad (1-5, cada una por separado):\n");
	for (i = 0; i < NUM_ADAPT; i++) {
		printf("   - %s: %d\n", ITEMS_ADAPT[i].nombre, e->adaptabilidad[i]);
	}
	if (a->tieneHistorial) {
		printf("   - Evolucion longitudinal (vs. sesion previa): %+.2f puntos en promedio.\n",
			   a->deltaAdaptabilidad);
	}
	
	/* Innovacion 5a: Andamiaje adaptativo en consola */
	printf("\n3. Andamiaje personalizado (siguiente micro-reto sugerido):\n");
	printf("   - Para fortalecer [%s] (%d/5): %s\n",
		   ITEMS_ADAPT[a->pilarMasDebil].nombre,
		   e->adaptabilidad[a->pilarMasDebil],
		   MICRO_TAREAS_CAAS[a->pilarMasDebil]);
	printf("====================================================================\n");
}

static void mostrarPanelOrientador(const Estudiante *e, const AnalisisV5 *a)
{
	static const char *const ETIQUETAS_RIESGO[3] = {
		"BAJO segun el conteo de palabras (NO descarta malestar: converse igual)",
			"MODERADO (requiere acompanamiento focalizado)",
			"ALTO (bloqueo emocional + baja adaptabilidad -> activar protocolo)"
	};
	int r, i;
	int base = primeraDelBloque(BLOQUE_RECUERDOS);
	
	printf("\n===== PANEL PRIVADO DEL ORIENTADOR V5 (no es un instrumento clinico) =====\n");
	printf("Estudiante: %s\n\n", e->nombreEstudiante);
	printf("Lea con el estudiante lo que sintio en sus recuerdos tempranos:\n");
	for (r = 0; r < NUM_RECUERDOS; r++) {
		const char *escena = e->respuestas[base + r * CAMPOS_RECUERDO];
		const char *sentir = e->respuestas[base + r * CAMPOS_RECUERDO + 1];
		const char *titulo = e->respuestas[base + r * CAMPOS_RECUERDO + 2];
		
		printf("  Recuerdo %d: \"%s\"\n    Escena: %s\n    Sintio: %s\n", r + 1,
			   titulo[0] ? titulo : "(sin titulo)",
			   escena[0] ? escena : "(sin respuesta)",
			   sentir[0] ? sentir : "(sin respuesta)");
	}
	
	printf("\nConteo bruto RIASEC   : R=%d | I=%d | A=%d | S=%d | E=%d | C=%d\n",
		   a->puntajesBrutos[DIM_REALISTA], a->puntajesBrutos[DIM_INVESTIGADOR],
		   a->puntajesBrutos[DIM_ARTISTICO], a->puntajesBrutos[DIM_SOCIAL],
		   a->puntajesBrutos[DIM_EMPRENDEDOR], a->puntajesBrutos[DIM_CONVENCIONAL]);
	printf("Puntaje ponderado CCI: R=%.1f | I=%.1f | A=%.1f | S=%.1f | E=%.1f | C=%.1f\n",
		   a->puntajesPonderados[DIM_REALISTA], a->puntajesPonderados[DIM_INVESTIGADOR],
		   a->puntajesPonderados[DIM_ARTISTICO], a->puntajesPonderados[DIM_SOCIAL],
		   a->puntajesPonderados[DIM_EMPRENDEDOR], a->puntajesPonderados[DIM_CONVENCIONAL]);
	
	printf("\n[CONTEO DE AFECTO NEGATIVO E INDECISION - ayuda para conversar, no es evaluacion emocional]\n");
	printf("  - Marcadores de afecto negativo en recuerdos: %d\n", a->afectoNegativoCount);
	printf("  - Nivel de riesgo de indecisibilidad        : %s\n",
		   ETIQUETAS_RIESGO[a->indiceIndecision]);
	
	for (i = 0; i < NUM_ADAPT; i++) {
		if (e->adaptabilidad[i] <= ADAPT_BAJO) {
			printf("  - Tema prioritario a conversar: \"%s\" = %d/5.\n",
				   ITEMS_ADAPT[i].nombre, e->adaptabilidad[i]);
		}
	}
	
	printf("\nIMPORTANTE: este programa NO detecta ni descarta malestar emocional clinico.\n"
		   "Si el nivel de riesgo es MODERADO o ALTO, converse con el estudiante y siga el\n"
		   "protocolo de bienestar de su institucion.\n"
		   "==========================================================================\n");
}

/* ------------------------------------------------------------------------- */
/* Persistencia (TXT, CSV y JSON Lines interoperable)                         */
/* ------------------------------------------------------------------------- */

static FILE *abrirAnexar(const char *ruta)
{
#ifdef _WIN32
	return fopen(ruta, "ab");
#else
	FILE *f;
	int fd = open(ruta, O_WRONLY | O_CREAT | O_APPEND | O_NOFOLLOW, S_IRUSR | S_IWUSR);
	
	if (fd < 0) {
		return NULL;
	}
	f = fdopen(fd, "ab");
	if (f == NULL) {
		close(fd);
	}
	return f;
#endif
}

static int cerrarArchivo(FILE *f)
{
	int ok = (ferror(f) == 0);
	if (fclose(f) != 0) {
		ok = 0;
	}
	return ok;
}

/* Escribe un texto sin su salto de linea final (las preguntas ya lo traen). */
static void escribirSinSalto(FILE *f, const char *s)
{
	size_t n = strlen(s);
	
	if (n > 0 && s[n - 1] == '\n') {
		n--;
	}
	fwrite(s, 1, n, f);
}

static void escribirReporte(FILE *f, const Estudiante *e, const AnalisisV5 *a)
{
	int i, bloqueActual = 0;
	char nivel[64];
	
	fprintf(f, "==================================================\n");
	describirNivel(e, nivel, sizeof nivel);
	fprintf(f, "EXPEDIENTE VOCACIONAL V5: %s | Edad: %d | Nivel: %s\n",
			e->nombreEstudiante, e->edad, nivel);
	fprintf(f, "Institucion/Organizacion: %s | Fecha: %s | Orientador: %s (%c)\n",
			e->institucionEducativa, e->fechaAplicacion, e->orientador, e->modalidad);
	if (a->dominante < 0) {
		fprintf(f, "Perfil RIASEC: sin evidencia suficiente (hipotesis ponderada)\n");
	} else {
		fprintf(f, "Perfil RIASEC (ponderado): %s (%.0f%%) | Secundario: %s (%.0f%%)\n",
				NOMBRES_CORTOS[a->dominante], a->afinidadCoseno[a->dominante] * 100.0,
				(a->secundario >= 0) ? NOMBRES_CORTOS[a->secundario] : "sin evidencia",
				(a->secundario >= 0) ? a->afinidadCoseno[a->secundario] * 100.0 : 0.0);
	}
	fprintf(f, "Indice Indecision EPCD: %d (Afecto negativo=%d) | ",
			a->indiceIndecision, a->afectoNegativoCount);
	if (a->tieneHistorial) {
		fprintf(f, "Delta CAAS: %+.2f\n", a->deltaAdaptabilidad);
	} else {
		fprintf(f, "Delta CAAS: sin sesion previa\n");
	}
	fprintf(f, "Adaptabilidad (1-5): ");
	for (i = 0; i < NUM_ADAPT; i++) {
		fprintf(f, "%s=%d%s", ITEMS_ADAPT[i].nombre, e->adaptabilidad[i],
				(i < NUM_ADAPT - 1) ? "; " : "\n");
	}
	
	for (i = 0; i < NUM_PREGUNTAS; i++) {
		if (PREGUNTAS[i].bloque != bloqueActual) {
			bloqueActual = PREGUNTAS[i].bloque;
			fprintf(f, "\n[%s]\n", ENCABEZADOS[bloqueActual - 1]);
		}
		fputs("P: ", f);
		escribirSinSalto(f, textoPregunta(i, e->edad));
		fprintf(f, "\nR: %s\n",
				e->respuestas[i][0] ? e->respuestas[i] : "(sin respuesta)");
	}
	fprintf(f, "\n[CIERRE DEL ESTUDIANTE]\n");
	for (i = 0; i < NUM_CIERRE; i++) {
		escribirSinSalto(f, PREGUNTAS_CIERRE[i]);
		fprintf(f, "\n   %s\n", e->cierre[i][0] ? e->cierre[i] : "(sin respuesta)");
	}
	fprintf(f, "Comentario del estudiante sobre la sintesis: %s\n",
			e->comentarioSintesis[0] ? e->comentarioSintesis : "(sin comentario)");
	fprintf(f, "==================================================\n\n");
}

static int guardarReporte(const Estudiante *e, const AnalisisV5 *a)
{
	FILE *f = abrirAnexar(ARCHIVO_SALIDA);
	
	if (f == NULL) {
		fprintf(stderr, "Error: no se pudo abrir '%s' (%s).\n", ARCHIVO_SALIDA, strerror(errno));
		return 0;
	}
	escribirReporte(f, e, a);
	if (!cerrarArchivo(f)) {
		fprintf(stderr, "Error: fallo la escritura en '%s'.\n", ARCHIVO_SALIDA);
		return 0;
	}
	return 1;
}

static void escribirCampoCsv(FILE *f, const char *s)
{
	fputc('"', f);
	if (s[0] == '=' || s[0] == '+' || s[0] == '-' || s[0] == '@') {
		fputc('\'', f);
	}
	for (; *s != '\0'; s++) {
		if (*s == '"') {
			fputc('"', f);
		}
		fputc(*s, f);
	}
	fputc('"', f);
}

static int anexarCSV(const Estudiante *e, const AnalisisV5 *a)
{
	FILE *f = abrirAnexar(ARCHIVO_CSV);
	char modalidad[2];
	int i;
	
	if (f == NULL) {
		fprintf(stderr, "Error: no se pudo abrir '%s' (%s).\n", ARCHIVO_CSV, strerror(errno));
		return 0;
	}
	modalidad[0] = e->modalidad;
	modalidad[1] = '\0';
	if (fseek(f, 0, SEEK_END) == 0 && ftell(f) == 0) {
		fprintf(f, "Fecha,Estudiante,Edad,Nivel,Grado_Semestre,Institucion,Modalidad,"
				"RIASEC_1,RIASEC_2,Preocupacion,Control,Curiosidad,Confianza\n");
	}
	escribirCampoCsv(f, e->fechaAplicacion);
	fputc(',', f);
	escribirCampoCsv(f, e->nombreEstudiante);
	fprintf(f, ",%d,", e->edad);
	escribirCampoCsv(f, nombreNivel(e->nivel));
	if (e->nivel == NIVEL_NINGUNO) {
		fputc(',', f);
	} else {
		fprintf(f, ",%d", e->gradoSemestre);
	}
	fputc(',', f);
	escribirCampoCsv(f, e->institucionEducativa);
	fputc(',', f);
	escribirCampoCsv(f, modalidad);
	fputc(',', f);
	escribirCampoCsv(f, (a->dominante >= 0) ? NOMBRES_CORTOS[a->dominante] : "SIN_EVIDENCIA");
	fputc(',', f);
	escribirCampoCsv(f, (a->secundario >= 0) ? NOMBRES_CORTOS[a->secundario] : "SIN_EVIDENCIA");
	for (i = 0; i < NUM_ADAPT; i++) {
		fprintf(f, ",%d", e->adaptabilidad[i]);
	}
	fputc('\n', f);
	if (!cerrarArchivo(f)) {
		fprintf(stderr, "Error: fallo la escritura en '%s'.\n", ARCHIVO_CSV);
		return 0;
	}
	return 1;
}

/* Innovacion 5b: Exportacion JSON Lines interoperable (sin PII directo, anonimizado) */
static int exportarJsonInteroperable(const Estudiante *e, const AnalisisV5 *a)
{
	FILE *fj = abrirAnexar(ARCHIVO_JSONL);
	
	if (fj == NULL) {
		fprintf(stderr, "Error: no se pudo abrir '%s' (%s).\n", ARCHIVO_JSONL, strerror(errno));
		return 0;
	}
	fprintf(fj, "{\"fecha\":\"%s\",\"edad\":%d,\"nivel\":\"%c\",\"grado_sem\":%d,"
			"\"riasec_vector\":[%.3f,%.3f,%.3f,%.3f,%.3f,%.3f],"
			"\"dominante\":\"%s\",\"secundario\":\"%s\","
			"\"caas\":[%d,%d,%d,%d],\"riesgo_indecision\":%d,\"delta_caas\":",
			e->fechaAplicacion, e->edad, e->nivel, e->gradoSemestre,
			a->afinidadCoseno[0], a->afinidadCoseno[1], a->afinidadCoseno[2],
			a->afinidadCoseno[3], a->afinidadCoseno[4], a->afinidadCoseno[5],
			(a->dominante >= 0) ? NOMBRES_CORTOS[a->dominante] : "N/A",
			(a->secundario >= 0) ? NOMBRES_CORTOS[a->secundario] : "N/A",
			e->adaptabilidad[0], e->adaptabilidad[1], e->adaptabilidad[2], e->adaptabilidad[3],
			a->indiceIndecision);
	if (a->tieneHistorial) {
		fprintf(fj, "%.2f}\n", a->deltaAdaptabilidad);
	} else {
		fprintf(fj, "null}\n");
	}
	if (!cerrarArchivo(fj)) {
		fprintf(stderr, "Error: fallo la escritura en '%s'.\n", ARCHIVO_JSONL);
		return 0;
	}
	return 1;
}

static void guardarResultados(const Estudiante *e, const AnalisisV5 *a)
{
	int txt, csv, json;
	
	if (!e->consentimiento) {
		printf("\nNo hay autorizacion: los datos NO se guardaron.\n");
		return;
	}
	txt = guardarReporte(e, a);
	csv = anexarCSV(e, a);
	json = exportarJsonInteroperable(e, a);
	if (txt && csv && json) {
		printf("\nDatos guardados en '%s', '%s' y '%s'.\n",
			   ARCHIVO_SALIDA, ARCHIVO_CSV, ARCHIVO_JSONL);
	} else {
		printf("\nATENCION: no se pudo guardar todo (TXT: %s, CSV: %s, JSONL: %s).\n"
			   "Avise a su orientador antes de cerrar el programa.\n",
			   txt ? "ok" : "ERROR", csv ? "ok" : "ERROR", json ? "ok" : "ERROR");
	}
}

/* ------------------------------------------------------------------------- */
/* Flujo principal                                                            */
/* ------------------------------------------------------------------------- */

static int pedirComentarioSintesis(Estudiante *e)
{
	int hayDesacuerdo = 0;
	
	if (!leerSiNo("Hay algo de esta sintesis que NO te represente? (S/N):\n", &hayDesacuerdo)) {
		return 0;
	}
	if (hayDesacuerdo) {
		return leerObligatorio("Cuentanos que parte no te representa y por que:\n",
							   e->comentarioSintesis, sizeof e->comentarioSintesis);
	}
	snprintf(e->comentarioSintesis, sizeof e->comentarioSintesis,
			 "Sin observaciones: el estudiante indico que la sintesis lo representa.");
	return 1;
}

static int aplicarEntrevista(Estudiante *e)
{
	AnalisisV5 a;
	int verPanel = 0;
	
	if (!capturarDatosBasicos(e)) {
		return 0;
	}
	mostrarInstrucciones();
	if (!capturarBloquesNarrativos(e) || !evaluarAdaptabilidadCarrera(e)
		|| !capturarCierre(e)) {
		return 0;
	}
		
		ejecutarAnalisisIntegralV5(e, &a);
		mostrarSintesis(e, &a);
		if (!pedirComentarioSintesis(e)) {
			return 0;
		}
		
		guardarResultados(e, &a);
		if (!leerSiNo("\n(Orientador) Desea ver el panel privado? (S/N):\n", &verPanel)) {
			return 0;
		}
		if (verPanel) {
			mostrarPanelOrientador(e, &a);
		}
		return 1;
}

int main(void)
{
	Estudiante *est = malloc(sizeof *est);
	int otro = 1;
	int estado = EXIT_SUCCESS;
	
	if (est == NULL) {
		fprintf(stderr, "Error: sin memoria.\n");
		return EXIT_FAILURE;
	}
	printf("=== SISTEMA DE ORIENTACION VOCACIONAL NARRATIVA V5 (CCI + Motor Hibrido) ===\n");
	while (otro) {
		memset(est, 0, sizeof *est);
		if (!aplicarEntrevista(est)) {
			fprintf(stderr, "\nLa entrada termino antes de completar la entrevista; "
					"no se guardo nada de esta sesion.\n");
			estado = EXIT_FAILURE;
			break;
		}
		if (!leerSiNo("\nDesea registrar otro estudiante? (S/N):\n", &otro)) {
			break;
		}
	}
	free(est);
	return estado;
}
