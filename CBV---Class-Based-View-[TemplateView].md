No arquivo de urls.py, há a possibilidade de colocar somente uma página HTML, ou seja, sem contexto, sem models etc.

Para isso é necessário importar:
`from django.views.generic.base import TemplateView`

e fazer a seguinte referência
`path('home2/', TemplateView.as_view(template_name='home2.html'), name="home2"),`

[Template View DOC](https://docs.djangoproject.com/en/2.1/ref/class-based-views/base/#django.views.generic.base.TemplateView)