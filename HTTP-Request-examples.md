Import the json on Postman

`
{
	"info": {
		"_postman_id": "c103f4cf-5ca4-4bbb-8651-a70936a95a4c",
		"name": "algamoneyapi",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"_postman_id": "40ed5d78-b3f3-44d7-82ed-01e58b3925ec",
			"name": "Pesquisar Lancamentos",
			"request": {
				"auth": {
					"type": "noauth"
				},
				"method": "GET",
				"header": [
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk3MTU4NjcsInVzZXJfbmFtZSI6ImFkbWluQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX0NBREFTVFJBUl9DQVRFR09SSUEiLCJST0xFX1BFU1FVSVNBUl9QRVNTT0EiLCJST0xFX1JFTU9WRVJfUEVTU09BIiwiUk9MRV9DQURBU1RSQVJfTEFOQ0FNRU5UTyIsIlJPTEVfUEVTUVVJU0FSX0xBTkNBTUVOVE8iLCJST0xFX1JFTU9WRVJfTEFOQ0FNRU5UTyIsIlJPTEVfQ0FEQVNUUkFSX1BFU1NPQSIsIlJPTEVfUEVTUVVJU0FSX0NBVEVHT1JJQSJdLCJqdGkiOiI1MTA5NGNjZS02NjU2LTQ0NWItYjAyMi04MTIxZTU3NDdiYTMiLCJjbGllbnRfaWQiOiJhbmd1bGFyIiwic2NvcGUiOlsicmVhZCIsIndyaXRlIl19.iqJKPIy4wniSSQfpWkLbKPz38ALu0wGKyR8IxmmJiPo"
					}
				],
				"body": {},
				"url": {
					"raw": "localhost:8080/lancamentos?size=4&page=3",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"lancamentos"
					],
					"query": [
						{
							"key": "size",
							"value": "4"
						},
						{
							"key": "page",
							"value": "3"
						}
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "67fdd921-ee17-4525-a766-ded6800aae9d",
			"name": "Pesquisar Lancamentos - BASIC",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "admin",
							"type": "string"
						},
						{
							"key": "username",
							"value": "admin@algamoney.com",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk3MTU4NjcsInVzZXJfbmFtZSI6ImFkbWluQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX0NBREFTVFJBUl9DQVRFR09SSUEiLCJST0xFX1BFU1FVSVNBUl9QRVNTT0EiLCJST0xFX1JFTU9WRVJfUEVTU09BIiwiUk9MRV9DQURBU1RSQVJfTEFOQ0FNRU5UTyIsIlJPTEVfUEVTUVVJU0FSX0xBTkNBTUVOVE8iLCJST0xFX1JFTU9WRVJfTEFOQ0FNRU5UTyIsIlJPTEVfQ0FEQVNUUkFSX1BFU1NPQSIsIlJPTEVfUEVTUVVJU0FSX0NBVEVHT1JJQSJdLCJqdGkiOiI1MTA5NGNjZS02NjU2LTQ0NWItYjAyMi04MTIxZTU3NDdiYTMiLCJjbGllbnRfaWQiOiJhbmd1bGFyIiwic2NvcGUiOlsicmVhZCIsIndyaXRlIl19.iqJKPIy4wniSSQfpWkLbKPz38ALu0wGKyR8IxmmJiPo"
					}
				],
				"body": {},
				"url": {
					"raw": "localhost:8080/lancamentos?size=4&page=3",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"lancamentos"
					],
					"query": [
						{
							"key": "size",
							"value": "4"
						},
						{
							"key": "page",
							"value": "3"
						}
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "870d2411-1f9c-47f2-ad40-cd05767e706e",
			"name": "Cadastrar Lancamentos - BASIC",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "admin",
							"type": "string"
						},
						{
							"key": "username",
							"value": "admin@algamoney.com",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk3MTU4NjcsInVzZXJfbmFtZSI6ImFkbWluQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX0NBREFTVFJBUl9DQVRFR09SSUEiLCJST0xFX1BFU1FVSVNBUl9QRVNTT0EiLCJST0xFX1JFTU9WRVJfUEVTU09BIiwiUk9MRV9DQURBU1RSQVJfTEFOQ0FNRU5UTyIsIlJPTEVfUEVTUVVJU0FSX0xBTkNBTUVOVE8iLCJST0xFX1JFTU9WRVJfTEFOQ0FNRU5UTyIsIlJPTEVfQ0FEQVNUUkFSX1BFU1NPQSIsIlJPTEVfUEVTUVVJU0FSX0NBVEVHT1JJQSJdLCJqdGkiOiI1MTA5NGNjZS02NjU2LTQ0NWItYjAyMi04MTIxZTU3NDdiYTMiLCJjbGllbnRfaWQiOiJhbmd1bGFyIiwic2NvcGUiOlsicmVhZCIsIndyaXRlIl19.iqJKPIy4wniSSQfpWkLbKPz38ALu0wGKyR8IxmmJiPo"
					},
					{
						"key": "Content-Type",
						"value": "application/json"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"descricao\": \"Almoço\",\n    \"dataVencimento\": \"2018-06-24\",\n    \"dataPagamento\": null,\n    \"valor\": 1040.32,\n    \"observacao\": null,\n    \"tipo\": \"DESPESA\",\n    \"categoria\": {\"codigo\":2},\n    \"pessoa\": {\"codigo\": 3}\n    \n}"
				},
				"url": {
					"raw": "localhost:8080/lancamentos",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"lancamentos"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "8d15451c-5032-4f45-b0a8-09d2235f338e",
			"name": "Atualizar Lancamentos - BASIC",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "admin",
							"type": "string"
						},
						{
							"key": "username",
							"value": "admin@algamoney.com",
							"type": "string"
						}
					]
				},
				"method": "PUT",
				"header": [
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk3MTU4NjcsInVzZXJfbmFtZSI6ImFkbWluQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX0NBREFTVFJBUl9DQVRFR09SSUEiLCJST0xFX1BFU1FVSVNBUl9QRVNTT0EiLCJST0xFX1JFTU9WRVJfUEVTU09BIiwiUk9MRV9DQURBU1RSQVJfTEFOQ0FNRU5UTyIsIlJPTEVfUEVTUVVJU0FSX0xBTkNBTUVOVE8iLCJST0xFX1JFTU9WRVJfTEFOQ0FNRU5UTyIsIlJPTEVfQ0FEQVNUUkFSX1BFU1NPQSIsIlJPTEVfUEVTUVVJU0FSX0NBVEVHT1JJQSJdLCJqdGkiOiI1MTA5NGNjZS02NjU2LTQ0NWItYjAyMi04MTIxZTU3NDdiYTMiLCJjbGllbnRfaWQiOiJhbmd1bGFyIiwic2NvcGUiOlsicmVhZCIsIndyaXRlIl19.iqJKPIy4wniSSQfpWkLbKPz38ALu0wGKyR8IxmmJiPo"
					},
					{
						"key": "Content-Type",
						"value": "application/json"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"descricao\": \"Almoço\",\n    \"dataVencimento\": \"2018-06-24\",\n    \"dataPagamento\": null,\n    \"valor\": 1040.32,\n    \"observacao\": null,\n    \"tipo\": \"DESPESA\",\n    \"categoria\": {\"codigo\":2},\n    \"pessoa\": {\"codigo\": 4}\n    \n}"
				},
				"url": {
					"raw": "localhost:8080/lancamentos/16",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"lancamentos",
						"16"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "8c14ad3a-d247-4a2b-a476-f813c89b12f0",
			"name": "Resumo Lancamentos",
			"request": {
				"auth": {
					"type": "noauth"
				},
				"method": "GET",
				"header": [
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk3NjgwNTIsInVzZXJfbmFtZSI6ImFkbWluQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX0NBREFTVFJBUl9DQVRFR09SSUEiLCJST0xFX1BFU1FVSVNBUl9QRVNTT0EiLCJST0xFX1JFTU9WRVJfUEVTU09BIiwiUk9MRV9DQURBU1RSQVJfTEFOQ0FNRU5UTyIsIlJPTEVfUEVTUVVJU0FSX0xBTkNBTUVOVE8iLCJST0xFX1JFTU9WRVJfTEFOQ0FNRU5UTyIsIlJPTEVfQ0FEQVNUUkFSX1BFU1NPQSIsIlJPTEVfUEVTUVVJU0FSX0NBVEVHT1JJQSJdLCJqdGkiOiJiYWQyOTQzNC1jZGRlLTRlMzMtOTNkZi0yNzZmOGQ2ZDk4OWEiLCJjbGllbnRfaWQiOiJhbmd1bGFyIiwic2NvcGUiOlsicmVhZCIsIndyaXRlIl19.0uofjRSdZIWTq1Li3NOBBqwCvUxLk0hSo18XgZN-GJc"
					}
				],
				"body": {},
				"url": {
					"raw": "localhost:8080/lancamentos?resumo",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"lancamentos"
					],
					"query": [
						{
							"key": "resumo",
							"value": null
						}
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "9a96f153-22b6-4d91-83eb-9ec93709994b",
			"name": "Listar Categorias",
			"request": {
				"method": "GET",
				"header": [
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk2MzA1MjUsInVzZXJfbmFtZSI6Im1hcmlhQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX1BFU1FVSVNBUl9MQU5DQU1FTlRPIiwiUk9MRV9QRVNRVUlTQVJfQ0FURUdPUklBIiwiUk9MRV9QRVNRVUlTQVJfUEVTU09BIl0sImp0aSI6IjEyMjRlMGE1LTdmY2YtNDAwZC05MzcyLWYyZjc4ODQ2MGEyYyIsImNsaWVudF9pZCI6ImFuZ3VsYXIiLCJzY29wZSI6WyJyZWFkIiwid3JpdGUiXX0.u6nqleSL5SLswe0qU_Gdp-mtWtaezMI2RcynOL1aYd8"
					}
				],
				"body": {},
				"url": {
					"raw": "localhost:8080/categorias",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"categorias"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "a1c52582-d978-4d2d-bc28-10e62d3b53c5",
			"name": "Listar Categorias - BASIC",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "admin",
							"type": "string"
						},
						{
							"key": "username",
							"value": "admin@algamoney.com",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"body": {},
				"url": {
					"raw": "localhost:8080/categorias",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"categorias"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "2b4f9d26-5c2c-4d0b-8207-fc064e45002a",
			"name": "Pesquisar Pessoas - BASIC",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "admin",
							"type": "string"
						},
						{
							"key": "username",
							"value": "admin@algamoney.com",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"body": {},
				"url": {
					"raw": "localhost:8080/categorias",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"categorias"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "0247509f-b07d-4605-a155-be966c80398d",
			"name": "Cadastrar Categoria",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json"
					},
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk2MzEwNTgsInVzZXJfbmFtZSI6ImFkbWluQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX0NBREFTVFJBUl9DQVRFR09SSUEiLCJST0xFX1BFU1FVSVNBUl9QRVNTT0EiLCJST0xFX1JFTU9WRVJfUEVTU09BIiwiUk9MRV9DQURBU1RSQVJfTEFOQ0FNRU5UTyIsIlJPTEVfUEVTUVVJU0FSX0xBTkNBTUVOVE8iLCJST0xFX1JFTU9WRVJfTEFOQ0FNRU5UTyIsIlJPTEVfQ0FEQVNUUkFSX1BFU1NPQSIsIlJPTEVfUEVTUVVJU0FSX0NBVEVHT1JJQSJdLCJqdGkiOiIyNjhlYzExYS1lOWZhLTQ0ZTYtYjQzNC1jZDg5OTk3ZTQ3Y2YiLCJjbGllbnRfaWQiOiJhbmd1bGFyIiwic2NvcGUiOlsicmVhZCIsIndyaXRlIl19.7g_XI71SW2jP3yXfKxzVWAY4vJOEZhH1F2IuPpi44EY"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n\t\"nome\" : \"Mestre\"\n}"
				},
				"url": {
					"raw": "localhost:8080/categorias",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"categorias"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "a1164ff5-9115-437f-ad2b-b6d32d114630",
			"name": "Novo Access Token",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "@ngul@r0",
							"type": "string"
						},
						{
							"key": "username",
							"value": "angular",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/x-www-form-urlencoded"
					}
				],
				"body": {
					"mode": "urlencoded",
					"urlencoded": [
						{
							"key": "client",
							"value": "angular",
							"type": "text"
						},
						{
							"key": "username",
							"value": "admin@algamoney.com",
							"type": "text"
						},
						{
							"key": "password",
							"value": "admin",
							"type": "text"
						},
						{
							"key": "grant_type",
							"value": "password",
							"type": "text"
						}
					]
				},
				"url": {
					"raw": "localhost:8080/oauth/token",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"oauth",
						"token"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "26dd10f9-1255-4d3a-915e-8024d2cd2dd9",
			"name": "Refresh Access Token",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "@ngul@r0",
							"type": "string"
						},
						{
							"key": "username",
							"value": "angular",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/x-www-form-urlencoded"
					}
				],
				"body": {
					"mode": "urlencoded",
					"urlencoded": [
						{
							"key": "grant_type",
							"value": "refresh_token",
							"type": "text"
						}
					]
				},
				"url": {
					"raw": "localhost:8080/oauth/token",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"oauth",
						"token"
					]
				}
			},
			"response": []
		},
		{
			"_postman_id": "22126bca-53ef-4ff9-a310-623135ccb03e",
			"name": "revoke token",
			"request": {
				"method": "DELETE",
				"header": [
					{
						"key": "Authorization",
						"value": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Mjk3MTU4NjcsInVzZXJfbmFtZSI6ImFkbWluQGFsZ2Ftb25leS5jb20iLCJhdXRob3JpdGllcyI6WyJST0xFX0NBREFTVFJBUl9DQVRFR09SSUEiLCJST0xFX1BFU1FVSVNBUl9QRVNTT0EiLCJST0xFX1JFTU9WRVJfUEVTU09BIiwiUk9MRV9DQURBU1RSQVJfTEFOQ0FNRU5UTyIsIlJPTEVfUEVTUVVJU0FSX0xBTkNBTUVOVE8iLCJST0xFX1JFTU9WRVJfTEFOQ0FNRU5UTyIsIlJPTEVfQ0FEQVNUUkFSX1BFU1NPQSIsIlJPTEVfUEVTUVVJU0FSX0NBVEVHT1JJQSJdLCJqdGkiOiI1MTA5NGNjZS02NjU2LTQ0NWItYjAyMi04MTIxZTU3NDdiYTMiLCJjbGllbnRfaWQiOiJhbmd1bGFyIiwic2NvcGUiOlsicmVhZCIsIndyaXRlIl19.iqJKPIy4wniSSQfpWkLbKPz38ALu0wGKyR8IxmmJiPo"
					}
				],
				"body": {},
				"url": {
					"raw": "localhost:8080/tokens/revoke",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"tokens",
						"revoke"
					]
				}
			},
			"response": []
		}
	]
}
`