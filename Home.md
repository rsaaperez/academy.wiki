#Crear módulo en Odoo:
Usaremos la herramienta de generación de un modulo básico (SCAFFOLD):
Con la línea de comandos situado en la carpeta source de Odoo ejecutamos el siguiente comando:

    ..\runtime\python\python-oe.exe odoo.py scaffold Academy my-modules

Esto crea una carpeta llamada Academy dentro de la carpeta my-modules que contiene los módulos de Odoo que hayamos creado ahí.

Dentro de la carpeta Academy se generaron los archivos básicos de un módulo:

openacademy/\__openerp__.py (Manifiesto)

    # -*- coding: utf-8 -*-
    {
        'name': "Academy",
        'summary': """Manage trainings""",
    
        'description': """
    
        """,
    
        'author': "Your Company",
        'website': "http://www.yourcompany.com",
        # for the full list
        'category': 'Test',
        'version': '0.1',
    
        # any module necessary for this one to work correctly
        'depends': ['base'],
    
        # always loaded
        'data': [
            # 'security/ir.model.access.csv',
            'templates.xml',
        ],
        # only loaded in demonstration mode
        'demo': [
            'demo.xml',
        ],
    }

openacademy/\__init__.py (define los import necesarios)

    # -*- coding: utf-8 -*-
    from . import controllers
    from . import models

openacademy/controllers.py (manejador de datos)

    # -*- coding: utf-8 -*-
    from openerp import http

openacademy/demo.xml (carga de datos de ejemplo)

    <openerp>
        <data>
        <!--  -->
        </data>
    </openerp>

openacademy/models.py (define el modelo de los datos)

    # -*- coding: utf-8 -*-
    from openerp import models, fields, api

openacademy/security/ir.model.access.csv (define seguridad)

    id,name,model_id/id,group_id/id,perm_read,perm_write,perm_create,perm_unlink
    access_openacademy_openacademy,openacademy.openacademy,model_openacademy_openacademy,,1,0,0,0

openacademy/templates.xml (define como mostrar los datos)

    <openerp>
        <data>
        <!--  -->
        </data>
    </openerp>

#Directo al navegador:

A continuación empezamos a editar los archivos:

openacademy/controllers.py (definimos el modelo)

    # -*- coding: utf-8 -*-
    from openerp import http
    
    class Academy(http.Controller):
        @http.route('/academy/academy/', auth='public')
        def index(self, **kw):
            return "Hello, world"
    
    #     @http.route('/academy/academy/objects/', auth='public')
    #     def list(self, **kw):

Si instalaramos el modulo  podríamos acceder a la dirección http://localhost:8069/academy/academy/ y veriamos únicamente el mensaje Hello World

#Templates:

academy/controllers.py

    class Academy(http.Controller):
        @http.route('/academy/academy/', auth='public')
        def index(self, **kw):
            return http.request.render('academy.index', {
                'teachers': ["Diana Padilla", "Jody Caroll", "Lester Vaughn"],
            })
    
    #     @http.route('/academy/academy/objects/', auth='public')
    #     def list(self, **kw):

academy/templates.xml

    ...
    <openerp>
        <data>
            <template id="index">
                <title>Academy</title>
                <t t-foreach="teachers" t-as="teacher">
                  <p><t t-esc="teacher"/></p>
                </t>
            </template>
            <!-- <template id="object"> -->
            <!--   <h1><t t-esc="object.display_name"/></h1> -->
            <!--   <dl> -->
    ...

Ahora lo que hemos hecho es definir un array con unos datos fijos y mostrar en forma de lista y usando un iterador para que repita por cada valor del array.
Si actualizamos el modulo  podríamos acceder a la dirección http://localhost:8069/academy/academy/ y veriamos: 

#Guardando datos en Odoo

academy/models.py

    from openerp import models, fields, api
    
    class Teachers(models.Model):
        _name = 'academy.teachers'
    
        name = fields.Char()

academy/\__openerp__.py

    ...
        # always loaded
        'data': [
            'security/ir.model.access.csv',
            'templates.xml',
        ],
        # only loaded in demonstration mode
    ...

academy/security/ir.model.access.csv

    id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
    access_academy_teachers,access_academy_teachers,model_academy_teachers,,1,0,0,0

academy/demo.xml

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

academy/controllers.py

    class Academy(http.Controller):
        @http.route('/academy/academy/', auth='public')
        def index(self, **kw):
            Teachers = http.request.env['academy.teachers']
            return http.request.render('academy.index', {
                'teachers': Teachers.search([])
            })
    
    #     @http.route('/academy/academy/objects/', auth='public')

academy/templates.xml

    ...
            <template id="index">
                <title>Academy</title>
                <t t-foreach="teachers" t-as="teacher">
                    <p><t t-esc="teacher.id"/> <t t-esc="teacher.name"/></p>
                </t>
            </template>
            <!-- <template id="object"> -->
    ...

#Website Support:

academy/\__openerp__.py

    ...
        'version': '0.1',
    
        # any module necessary for this one to work correctly
        'depends': ['website'],
    
        # always loaded
        'data': [
    ...

academy/controllers.py

    from openerp import http
    
    class Academy(http.Controller):
        @http.route('/academy/academy/', auth='public', website=True)
        def index(self, **kw):
            Teachers = http.request.env['academy.teachers']
            return http.request.render('academy.index', {
    ...

academy/templates.xml

    <openerp>
        <data>
            <template id="index">
                <t t-call="website.layout">
                    <t t-set="title">Academy</t>
                    <div class="oe_structure">
                        <div class="container">
                            <t t-foreach="teachers" t-as="teacher">
                                <p><t t-esc="teacher.id"/> <t t-esc="teacher.name"/></p>
                            </t>
                        </div>
                    </div>
                </t>
            </template>
            <!-- <template id="object"> -->
    ...

Después de estos cambios el resultado es que el website muestra los datos guardados en la base de datos integrados en la web.

#Resultado final:
El modulo ahora consta de los siguientes archivos:

openacademy/\__init__.py

    # -*- coding: utf-8 -*-
    import controllers
    import models

openacademy/controllers.py

    # -*- coding: utf-8 -*-
    from openerp import http
    
    class Academy(http.Controller):
        @http.route('/academy/academy/', auth='public', website=True)
        def index(self, **kw):
            Teachers = http.request.env['academy.teachers']
            return http.request.render('academy.index', {
                'teachers': Teachers.search([])
            })

openacademy/demo.xml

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

openacademy/models.py

    # -*- coding: utf-8 -*-
    
    from openerp import models, fields, api
    
    class Teachers(models.Model):
        _name = 'academy.teachers'
        name = fields.Char()

openacademy/\__openerp__.py

    # -*- coding: utf-8 -*-
    {
        'name': "Academy",
    
        'summary': """
            Short (1 phrase/line) summary of the module's purpose, used as
            subtitle on modules listing or apps.openerp.com""",
    
        'description': """
            Long description of module's purpose
        """,
    
        'author': "Your Company",
        'website': "http://www.yourcompany.com",
    
        # Categories can be used to filter modules in modules listing
        # Check https://github.com/odoo/odoo/blob/master/openerp/addons/base/module/module_data.xml
        # for the full list
        'category': 'Uncategorized',
        'version': '0.2',
    
        # any module necessary for this one to work correctly
        'depends': ['website'],
    
        # always loaded
        'data': [
            'security/ir.model.access.csv',
            'templates.xml',
            'demo.xml'
        ],
        # only loaded in demonstration mode
        'demo': [
            'demo.xml',
        ],
    }

openacademy/security/ir.model.access.csv

    id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
    access_academy_teachers,access_academy_teachers,model_academy_teachers,,1,0,0,0

openacademy/templates.xml

    <openerp>
      <data>
        <template id="index">
          <t t-call="website.layout">
            <t t-set="title">Academy</t>
            <div class="oe_structure">
              <div class="container">
                <t t-foreach="teachers" t-as="teacher">
                  <p><t t-esc="teacher.id"/> <t t-esc="teacher.name"/></p>
                </t>
              </div>
            </div>
          </t>
        </template>
      </data>
    </openerp>
