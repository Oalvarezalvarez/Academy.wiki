-Primeros pasos

Para empezar necesitaremos tener instalado el Green Odoo. En este caso hemos usado la versión portable aunque también es posible hacerlo en una máquina virtual.

Se puede descargar aquí ----> Descargar Green Odoo (Portable)

En primer lugar instalamos un módulo básico (en principio vacío) para empezar a darle forma a nuestra web. Para ello, abrimos la terminal, nos situamos en la carpeta del odoo y ejecutamos el siguiente comando:

$ ./odoo.py scaffold Academy my-modules

Nos creará una carpeta my-modules con el Academy dentro de la carpeta donde tengamos el green odoo. Ya casi estamos listos para iniciar el servidor, solo hay que instalar el academy en la web. Para ello abrimos el navegador y escribimos: 

localhost:8069

Una vez dentro, buscamos entre los módulos disponibles, el Academy que acabamos de crear y clickamos en install.

Ahora procedemos a instalar un controlador. Dentro de la carpeta Academy hay un archivo llamado controllers.py. Dentro copiamos esto:

from openerp import http

class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        return "Hello, world"


Para poder ver correctamente su funcionamiento reiniciamos odoo. Luego abrimos la página: 

localhost:8069/academy/academy

Si todo va bien aparecerá Hello World en la pantalla.



-Añadiendo un Template

Ahora que ya tenemos nuestra página web en funcionamiento, habrá que añadirle un template con los elementos que queramos. Primero sustituímos lo que hemos copiado en controllers.py por: 

class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        return http.request.render('academy.index', {
            'teachers': ["Diana Padilla", "Jody Caroll", "Lester Vaughn"],
        })


Y en segundo mostramos el array teachers poniendo este codigo en templates.xml, que lo recorre y muestra su contenido:

<openerp>
    <data>
        <template id="index">
            <title>Academy</title>
            <t t-foreach="teachers" t-as="teacher">
              <p><t t-esc="teacher"/></p>
            </t>
        </template>


Reiniciamos el green odoo y cuando se abra de nuevo, entramos en el siguiente enlace:

http://localhost:8069/academy/academy/

Si todo funciona bien, nos aparecerá la lista de profesores en donde antes aparecía el hello world.

-Definimos el modelo

Creamos la clase Teachers, que tendrá el mismo modelo que el array teachers creado anteriormente. La definimos en models.py así:







from openerp import models, fields, api

class Teachers(models.Model):
    _name = 'academy.teachers'

    name = fields.Char()


Para acceder a esta clase añadimos al archivo __openerp__.py el siguiente código:

'data': [
        'security/ir.model.access.csv',
        'templates.xml',
    ],

Y por último le permitimos el acceso a través del manifest, en  ir.model.access.csv

id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_academy_teachers,access_academy_teachers,model_academy_teachers,,1,0,0,0

IMPORTANTE: Es necesario borrar la línea ya escrita en ese archivo, ya que sino se cancela el acceso y por lo tanto no funcionaría.

-Hacer el data

El siguiente paso es añadir un data de demostración, que será llamado desde el manifest. Para esto, añadimos este código en demo.xml 

<openerp>
    <data>
        <record id="padilla" model="academy.teachers">
            <field name="name">Diana Padilla</field>
        </record>
        <record id="carroll" model="academy.teachers">
            <field name="name">Jody Carroll</field>
        </record>
        <record id="vaughn" model="academy.teachers">
            <field name="name">Lester Vaughn</field>
        </record>
    </data>
</openerp>

Y por último, lo que necesitamos es acceder a él. Y para ello pondremos el código en el archivo controllers.py, el cual busca y devuelve los nombres de los profesores:
class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        Teachers = http.request.env['academy.teachers']
        return http.request.render('academy.index', {
            'teachers': Teachers.search([])
        })

Y en el templates.xml pegamos el codigo que viene a continuación para mostrar el data en la web. 

<template id="index">
            <title>Academy</title>
            <t t-foreach="teachers" t-as="teacher">
                <p><t t-esc="teacher.id"/> <t t-esc="teacher.name"/></p>
            </t>
        </template>
