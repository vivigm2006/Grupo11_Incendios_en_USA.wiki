La tabla Fire es la columna vertebral del proyecto. En ella se encuentran aproximandamente 1.88 millones de registros de incendios ocurridos en Estados Unidos desde 1992 hasta 2015. Los campos contenidos en esta tabla son:

- **FOD_ID** = Identificador único global.

- **FPA_ID** = Identificador único que contiene la información necesaria para rastrear el registro original en el conjunto de datos de origen.

- **SOURCE_SYSTEM_TYPE** = Tipo de base de datos o sistema de origen del que se extrajo el registro (federal, no federal o interinstitucional).

- **SOURCE_SYSTEM** = Nombre u otro identificador de la base de datos o sistema de origen del que se extrajo el registro.

- **NWCG_REPORTING_AGENCY =** Identificador activo de la unidad del National Wildlife Coordinating Group (NWCG) correspondiente a la agencia que elabora el informe del incendio (BIA = Bureau of Indian Affairs, BLM = Bureau of Land Management, BOR = Bureau of Reclamation, DOD = Department of Defense, DOE = Department of Energy, FS = Forest Service, FWS = Fish and Wildlife Service, IA = Interagency Organization, NPS = National Park Service, ST/C&L = State, County, or Local Organization, y TRIBE = Tribal Organization).

- **NWCG_REPORTING_UNIT_ID** = Identificador activo de la unidad NWCG correspondiente a la unidad que elabora el informe del incendio.

- **NWCG_REPORTING_UNIT_NAME** = Nombre activo de la unidad NWCG correspondiente a la unidad que elabora el informe del incendio.

- **SOURCE_REPORTING_UNIT** = Código de la unidad de la agencia que elabora el informe del incendio, basado en el código o nombre del conjunto de datos de origen.

- **SOURCE_REPORTING_UNIT_NAME** = Nombre de la unidad de la agencia que elabora el informe del incendio, basado en el código o nombre del conjunto de datos de origen.

- **LOCAL_FIRE_REPORT_ID** = Número o código que identifica de forma única un informe de incidente para una unidad informante y un año natural específicos.

- **LOCAL_INCIDENT_ID** = Número o código que identifica de forma única un incidente para una organización local de gestión de incendios en un año natural específico.

- **FIRE_CODE** = Código utilizado en la comunidad interinstitucional de incendios forestales para realizar el seguimiento y recopilar información sobre los costos de extinción de incendios de emergencia (https://www.firecode.gov/).

- **FIRE_NAME** = Nombre del incidente, obtenido del informe del incendio (fuente principal) o del informe ICS-209 (fuente secundaria).

- **ICS_209_INCIDENT_NUMBER** = Identificador del incidente (evento), obtenido del informe ICS-209.

- **ICS_209_NAME** = Nombre del incidente, obtenido del informe ICS-209.

- **MTBS_ID** = Identificador del incidente, obtenido del conjunto de datos de perímetros MTBS.

- **MTBS_FIRE_NAME** = Nombre del incidente, obtenido del conjunto de datos de perímetros MTBS. COMPLEX_NAME = Nombre del complejo bajo el cual se gestionó finalmente el incendio, cuando se pudo determinar.

- **FIRE_YEAR** = Año natural en el que se descubrió o confirmó la existencia del incendio.

- **DISCOVERY_DATE** = Fecha en la que se descubrió o confirmó la existencia del incendio.

- **DISCOVERY_DOY** = Día del año en el que se descubrió o confirmó la existencia del incendio.

- **DISCOVERY_TIME** = Hora del día en la que se descubrió o confirmó la existencia del incendio.

- **STAT_CAUSE_CODE** = Código de la causa (estadística) del incendio.

- **STAT_CAUSE_DESCR** = Descripción de la causa (estadística) del incendio.

- **CONT_DATE** = Fecha en la que se declaró el incendio contenido o controlado (mm/dd/aaaa, donde mm=mes, dd=día y aaaa=año).

- **CONT_DOY** = Día del año en el que se declaró el incendio contenido o controlado.

- **CONT_TIME** = Hora del día en la que se declaró el incendio contenido o controlado (hhmm, donde hh=hora y mm=minutos).

- **FIRE_SIZE** = Estimación de la superficie en acres dentro del perímetro final del incendio.

- **FIRE_SIZE_CLASS** = Código de tamaño del incendio basado en el número de acres dentro del perímetro final (A = mayor que 0 pero menor o igual a 0,25 acres; B = 0,26-9,9 acres; C = 10,0-99,9 acres; D = 100-299 acres; E = 300 a 999 acres; F = 1000 a 4999 acres; y G = 5000+ acres).

- **LATITUDE** = Latitud (NAD83) de la ubicación puntual del incendio (grados decimales).

- **LONGITUDE** = Longitud (NAD83) de la ubicación puntual del incendio (grados decimales).

- **OWNER_CODE** = Código del propietario principal o de la entidad responsable de la gestión del terreno en el punto de origen del incendio en el momento del incidente.

- **OWNER_DESCR** = Nombre del propietario principal o de la entidad responsable de la gestión del terreno en el punto de origen del incendio en el momento del incidente.

- **STATE** = Código alfabético de dos letras correspondiente al estado donde ardió (u se originó) el incendio, basado en la denominación nominal que figura en el informe del incendio.

- **COUNTY** = Condado, o entidad equivalente, donde ardió (u se originó) el incendio, basado en la denominación nominal que figura en el informe del incendio.

- **FIPS_CODE** = Código de tres dígitos de la publicación 6-4 de las Normas Federales de Procesamiento de Información (FIPS) para la representación de condados y entidades equivalentes.

- **FIPS_NAME** = Nombre del condado según la publicación 6-4 de las FIPS para la representación de condados y entidades equivalentes.