# DESCRIPCIÓN DEL PROYECTO GENERAL
## Recurso file
El recurso file se encargará de descargar y borrar archivos especificados en el parámetro de solicitud path y subir
archivos con los parámetros 
### Requerimientos por método:
1. showOptions:
a. Los métodos HTTP permitidos serán agregados al response header llamado Allow
b. La documentación de éste y otros recursos será manejada por el modelo OptionsDoc parte del
paquete utm.model, que ha sido anotado por @XmlRootElement y tiene como único atributo un
HashMap<HttpMethod, String>, donde será almacenada la relación método-descripción.
2. downloadFile:
a. Si el archivo a descargar no existe, debe mostrarse un error 404 al usuario en su representación, de
acuerdo al tipo de contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el
paquete utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades
de RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya
habría sido implementado en el paquete utm.rest.exception.
b. Descargar el archivo por medio del método implementado en FileServiceImpl.getFile y el regreso de
la vista DownloadView, parte del paquete utm.view
3. deleteFile
a. Si el archivo a borrar no existe, debe mostrarse un error 404 en su representación de acuerdo al tipo
de contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el paquete
utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de
RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría
sido implementado en el paquete utm.rest.exception
b. Borrar el archivo por medio del método implementado en FileServiceImpl.delete y el regreso del
String, que contiene el nombre del archivo borrado y el HTTP response status ACCEPTED.
4. uploadFile:
a. Si el archivo a subir es vacío, debe enviarse un ResponseEntity con Status BAD_REQUEST.
b. Subir el archivo por medio del método implementado en FileServiceImpl.uploadFile y regresar un
ResponseEntity con status CREATED y el link del nuevo recurso en el Header Location.

## Recurso directory
El recurso directory se encargará de listar el contenido de un directorio especificado en el parámetro dir.
Clase Controller y paquete org.paquete.base.utm.rest.DirectoryRest

### Requerimientos por método:
1. showOptions:
a. Los métodos HTTP permitidos serán agregados al response header llamado Allow
b. La documentación de este y otros recursos será manejada por el modelo OptionsDoc parte del paquete
utm.model, el cual ha sido anotado por @XmlRootElement y tiene como único atributo un
HashMap<HttpMethod, String>, donde será almacenada la relación método-descripción.
Curso: Computación avanzada en JAVA®
Certificado en Productividad Basada en Herramientas Tecnológicas
2. getFilesJSON
a. Si el directorio no existe, debe mostrarse un error 404 al usuario en su representación, de acuerdo al
tipo de contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el paquete
utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de
RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría
sido implementado en el paqute utm.rest.exception.
b. Cuando el directorio sea válido, la lista de archivos se debe realizar al invocar método
fileService.walkDir del servicio FileService y cada uno de los archivos leídos se extraerá la
información necesaria para crear una lista de tiempo utm.model.File, el cual implementa la interfaz
Serializable, es anotado por @XmlRootElement y cuenta con los siguientes atributos:
Cada uno de los atributos cuenta con su getter/setter respectivamente y el atributo _link, a su vez es
de tipo utm.model.Link el cual está conformado de los siguientes atributos con sus respectivos
getters/setters y los getters anotados con @XmlAttribute:
De esta manera se podrán extraer los elementos name, paht, fullP
Curso: Computación avanzada en JAVA®
Certificado en Productividad Basada en Herramientas Tecnológicas
3. getFilesXML
a. Si el directorio no existe, debe mostrarse un error 404 al usuario en su representación de acuerdo al
tipo de contenido solicitado (XML o JSON). Para hacer esto, se debe crear una clase en el paquete
utm.rest.exception llamada ResourceNotFoundException, que heredará las propiedades de
RuntimeException y a su vez será manejado por la clase CustomExceptionHandler, que ya habría
sido implementado en el paqute utm.rest.exception.
b. Cuando el directorio sea válido, la lista de archivos se debe realizar al invocar método
fileService.walkDir del servicio FileService y cada uno de los archivos leídos se extraerá la
información necesaria para crear una lista de tiempo utm.model.File, el cual implementa la interfaz
Serializable, es anotado por @XmlRootElement y cuenta con los siguientes atributos:
Cada uno de los atributos cuenta con su getter/setter respectivamente y el atributo _link, a su vez es
de tipo utm.model.Link el cual está conformado de los siguientes atributos con sus respectivos
getters/setters y los getters anotados con @XmlAttribute:
De esta manera, se podrán extraer los elementos name, paht, fullPath, sizeBytes y se creará un
elemento Link por cada archivo que se contiene en el directorio, el valor rel será siempre download y
href será creado dinámicamente por medio de la clase ServletUriComponentsBuilder
c. Finalmente, la lista que contiene los objetos de tipo File se agregará al atributo file de un objeto
FileLinkListResource, donde getFiles y getLinks se encuentra anotado con @XmlElement, como se
muestra a continuación

## Recurso notify
El recurso notify se encargará enviar y listar el registro de notificaciones.

2. getNotificationsJSON
a. Responderá al método HTTP GET del recurso notify con tipo de contenido text/json y
application/json y se encargará de listar las notificaciones registradas si existen al invocar el servicio
notificationService.getNofitications. Este método retorna una lista de objetos
utm.model.Notification el cual implementa la interfaz Serializable, es anotada por
@XmlRootElement, cuenta con los siguientes atributos y sus respectivos getters, setters y
constructores sobrecargados:
Los tres constuctores incializan la variable messageId con el método randomUUID().toString()
disponible en la clase java.util.UUID.
b. El método notificationService.getNotifications() simplemente retorna el resultado de
notificationRepository.getNotifications(). El repositorio NotificationRepository es parte del
paquete utm.repository y está integrado de una variable private static Map<String, Notification>
notificationDB que almacenará los objetos notification de acuerdo a un ID.
getNotifications: retorna los elementos de notificationDB en forma de lista de notification.
getNotification: retorna el elemento de notificationDB asociado con un id en específico de tipo
String.
createNotification: crea un objeto Notification a partir de los atributos necesarios como id,
toAddress, ccAddress, message y subject, y lo agrega a notificationDB y regresa el objeto creado.
updateNotification: actualiza un elemento de notificationDB utilizando el id y el objeto para
actualizarlo.
addNotification: agrega el objeto Notification a notificationDB asumiendo que el objeto
Notification ya cuenta con un Id.
c. De la misma manera que en ocasiones anteriores, la lista de objetos Notification será un atributo del
objeto response Map<String, Object> response de tipo HashTable<String, Object>, donde uno de
los elementos serán los _links que es la lista del recurso actual (notify) y el recurso padre (v1) de tipo
link y en data la lista de notification. En este caso no se generarán links independientes. 
3. getNotificationsXML
a. Responderá al método HTTP GET del recurso notify con tipo de contenido text/xml y
application/xml y se encargará de listar las notificaciones registradas si existen al invocar el servicio
notificationService.getNofitications, este método retorna una lista de objetos
utm.model.Notification, el cual implementa la interfaz Serializable, es anotada por
@XmlRootElement y cuenta con los siguientes atributos y sus respectivos getters, setters y
constructores sobrecargados:
Los tres constuctores incializan la variable messageId con el método randomUUID().toString(),
disponible en la clase java.util.UUID.
4. Finalmente, la lista que contiene los objetos de tipo Notification se agregará al atributo file de un objeto
NotificationLinkListResource donde getNotificationsy getLinks se encuentra anotado con @XmlElement
a. Responderá al método HTTP POST del recurso notify con cuatro parámetros de la solicitud subject,
message, to y cc, quien tomará estos elementos y los pasará al método notificationService.notify
de tal forma que toAddress y ccAddress siendo de tipo String se conviertan a lista al dividirlo
tomando en cuenta el carácter ; (punto y coma). Como referencia, tome en cuenta el método asList
de la clase Array y split de la clase String.
b. El response entity se generará sin cuerpo y con el estado ACCEPTED si no existió alguna excepción.
c. La respuesta esperada será algo como se muestra a continuación:
d. La implementación del servicio NotificationService cuenta con los siguientes elementos:
 mailSender: inyección del bean previamente configurado en el RootContext como
JavaMailSender. Este elemento se cubre desde la base de la práctica del tema número 12.
 notificationRepository: inyección del bean notificationRepository para tener acceso al
NotificationRepository.
 logger: referencia al logger por medio del método Logger.getLogger()
 getNotifications: como previamente se explicó, consume el método getNotifications del
repositorio notificationRepository.
 notify: este método es el más robusto de los anteriores, pues está definido como método
asíncrono por la anotación Async. El método crea un objeto de tipo notification y asigna por
medio de setters cada uno de los atributos subject, message, ccAddress y toAddress.
Después de crear el mensaje y enviarlo con el siguiente segmento de código, establece el
atributo status como SENT y se envía exitosamente o ERROR si occurrió un error