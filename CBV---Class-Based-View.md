## Apresentar somente uma página HTML sem contexto [TemplateView]

No arquivo de urls.py, há a possibilidade de colocar somente uma página HTML, ou seja, sem contexto, sem models etc.

Para isso é necessário importar:
`from django.views.generic.base import TemplateView`

e fazer a seguinte referência
`path('home2/', TemplateView.as_view(template_name='home2.html'), name="home2"),`

[Template View DOC](https://docs.djangoproject.com/en/2.1/ref/class-based-views/base/#django.views.generic.base.TemplateView)

***

## Apresentar somente uma página HTML sem contexto [HomePageView]
para isso é necessário no arquivo `views.py`, adicionar a seguinte lib: `from django.views.generic.base import TemplateView` depois declarar a classe `class HomePageView(TemplateView)` e por fim criar o método `def get_context_data(self, **kwargs):`


***

