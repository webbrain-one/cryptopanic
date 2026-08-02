

# Cliente no oficial en PHP para la API de CryptoPanic.com

CryptoPanic.com es una plataforma agregadora de noticias que indica el impacto en el precio y el mercado para traders y entusiastas de las criptomonedas. Los usuarios pueden votar para marcar señales de precio importantes, alcistas o bajistas.

## Instalación

	composer require adrifkat/cryptopanic

## Uso

> Obtén tu <AUTH_TOKEN> en la [página de la API de cryptopanic](https://cryptopanic.com/about/api/).

```php

$client = new \Adrifkat\Cryptopanic\Client('<AUTH_TOKEN>');
$postsResponse = $client->getPostsRequest()
	->setCurrencies(['BTC', 'XRP'])
	->setFilter('bearish')
	->send();
	
$portfolioResponse = $client->send();	

```

### Métodos de la solicitud de publicaciones

- `setFilter(string $value)`: Puedes usar cualquiera de los filtros de la interfaz usando este parámetro. Valores disponibles: rising|hot|bullish|bearish|important|saved|lol
- `setCurrencies(array $currencies)`: Filtra por monedas. Ejemplo: ['CURRENCY_CODE1', 'CURRENCY_CODE2']
- `setRegions(array $regions)`: Filtra por región. Regiones disponibles: en (Inglés), de (Alemán), nl (Holandés), es (Español), fr (Francés), it (Italiano), pt (Portugués), ru (Ruso). Ejemplo: ['en', 'nl']
- `setKind(string $value)`: Filtra por tipo. Valores disponibles: news|media
- `setFollowing(bool $following)`: Filtra solo el feed de "Seguidos", basado en las monedas que sigues
- `setPublic(bool $public))`: Habilita la API pública

# Licencia

MIT
