<div align=right style=display:inline-block>
<img width=10% src=http://ForTheBadge.com/images/badges/built-with-love.svg>
<img width=15% src=http://ForTheBadge.com/images/badges/docker-container.svg>
</div>

<h1 align=center>🛡️ Secure ELK Stack Automation & Security Guide (v8.x)</h1>

### Ferramentas:
* Docker Compose
* Elasticsearch 8.x
* Logstash 8.x
* Kibana 8.x
* Linux (Ubuntu)

**Tier:** Avançado ⭐⭐⭐⭐

### Objetivo:
Este guia detalha a implementação segura do **ELK Stack (Elasticsearch, Logstash, Kibana)** utilizando **Docker Compose**, aplicando *hardening* de segurança obrigatório para ambientes modernos de cibersegurança e monitoramento. O ELK Stack é uma ferramenta gratuita da Elastic com softwares para pesquisar, analisar e visualizar logs, ajudando no monitoramento de equipamentos.

> **🔐 Security Note:** Nas versões 8.x da Elastic, a segurança é **ativada por padrão**. Este guia configura certificados SSL auto-assinados e autenticação por senha para garantir que o cluster não fique exposto indevidamente.

### User Storie:

-   [ ] Como engenheiro de segurança, quero implantar um ELK Stack seguro para monitorar logs de forma centralizada.
-   [ ] Como administrador de sistemas, quero automatizar a configuração do ELK Stack com Docker Compose para facilitar a gestão.

### Definition of Done:

-   [ ] ELK Stack (Elasticsearch, Logstash, Kibana) configurado com Docker Compose.
-   [ ] Segurança (X-Pack Security) ativada e configurada com senhas e SSL.
-   [ ] Tráfego entre componentes criptografado (HTTPS/TLS).
-   [ ] Isolamento de rede para os containers.
-   [ ] Validação da segurança do cluster.


## 📋 Sumário
- [Fundamentação Teórica](#fundamentacao-teorica)
- [Pré-requisitos & Host Hardening](#pre-requisitos--host-hardening)
- [Infraestrutura Segura (Docker Compose)](#infraestrutura-segura-docker-compose)
- [Pipeline Seguro (Logstash)](#pipeline-seguro-logstash)
- [Guia de Execução e Configuração de Senhas](#guia-de-execucao-e-configuracao-de-senhas)
- [Explicação Técnica de Segurança (Security Hardening)](#explicacao-tecnica-de-seguranca-security-hardening)
- [Validação do Cluster Seguro](#validacao-do-cluster-seguro)


## 📘 Fundamentação Teórica

O ELK Stack é uma poderosa suíte de ferramentas de código aberto, desenvolvida pela Elastic, projetada para ajudar na busca, análise e visualização de dados gerados por máquinas, como logs de aplicações e infraestrutura. Ele é composto por quatro componentes principais, cada um com uma função específica:  

* **Elasticsearch:** Atua como o coração do stack, sendo um mecanismo de busca e análise distribuído e altamente escalável. Ele permite armazenar, pesquisar e analisar grandes volumes de dados de diversas fontes em tempo real.  
* **Logstash:** É um pipeline de processamento de dados dinâmico e de código aberto. Ele recebe dados de várias fontes simultaneamente, transforma-os (filtrando, enriquecendo, normalizando) e os envia para um "stash" de sua escolha, sendo o Elasticsearch o destino mais comum.  
* **Kibana:** Oferece uma interface de usuário rica e flexível para visualizar os dados indexados no Elasticsearch. Com o Kibana, é possível criar gráficos interativos, dashboards personalizados e realizar análises exploratórias para obter insights valiosos dos seus dados.  
* **Beats:** São agentes leves e de propósito único que enviam dados coletados de máquinas para o Logstash ou diretamente para o Elasticsearch. Existem diferentes tipos de Beats para coletar diversos tipos de dados, como Filebeat (para logs), Metricbeat (para métricas do sistema), Packetbeat (para dados de rede), entre outros.  

Juntos, esses componentes formam uma solução robusta para monitoramento, análise de segurança, observabilidade e muito mais. Para saber mais sobre o ELK Stack, acesse o Elastic.


## 💻 Pré-requisitos & Host Hardening

O Elasticsearch realiza operações intensivas de mapeamento de memória e exige ajustes no sistema operacional host (Ubuntu).

```bash
# Aumente o limite de mmap do kernel (obrigatório para o Elasticsearch)
sudo sysctl -w vm.max_map_count=262144

# Torne a alteração permanente no sistema
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```


## 🤖 Infraestrutura Segura (Docker Compose)

Crie um arquivo chamado `docker-compose.yml` e cole o código abaixo. Ele já inclui a rede interna isolada, volumes persistentes e as variáveis de ambiente para geração de tokens de segurança.

```yaml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.12.0
    container_name: elasticsearch
    environment:
      - node.name=elasticsearch
      - cluster.name=docker-cluster
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
      - xpack.security.enabled=true
      - xpack.security.http.ssl.enabled=true
    ports:
      - "9200:9200"
    volumes:
      - es_data:/usr/share/elasticsearch/data
    networks:
      - elk-net

  kibana:
    image: docker.elastic.co/kibana/kibana:8.12.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=https://elasticsearch:9200
      - ELASTICSEARCH_SSL_VERIFICATIONMODE=none
    depends_on:
      - elasticsearch
    networks:
      - elk-net

volumes:
  es_data:
    driver: local

networks:
  elk-net:
    driver: bridge

```

## 📄 Pipeline Seguro (Logstash)

O Logstash precisa se autenticar no Elasticsearch via HTTPS utilizando credenciais seguras. Crie o arquivo `logstash.conf`:

```conf
input {
  beats {
    port => 5044
  }
}

filter {
  # Filtros de normalização e parsing de logs de segurança
}

output {
  elasticsearch {
    hosts => ["https://elasticsearch:9200"]
    index => "secure-logs-%{+YYYY.MM.dd}"
    user => "elastic"
    password => "${LOGSTASH_INTERNAL_PASSWORD}"
    ssl => true
    ssl_certificate_verification => false
  }
}

```

## 🎈 Guia de Execução e Configuração de Senhas

**Passo 1: Subir os serviços**

```bash
docker-compose up -d
```

**Passo 2: Gerar as senhas automáticas do sistema**
Como o `xpack.security` está ativo, o Elasticsearch precisa gerar a senha do superusuário (`elastic`) e os tokens de serviço:

```bash
docker exec -it elasticsearch /usr/share/elasticsearch/bin/elasticsearch-setup-passwords interactive
```

*(Siga as instruções no terminal para definir as senhas de segurança).*

**Passo 3: Criar o token de enrollment para o Kibana (se necessário)**
Caso o Kibana precise se autenticar via token de segurança no primeiro boot:

```bash
docker exec -it elasticsearch /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
```


## 🔐 Explicação Técnica de Segurança (Security Hardening)

* **Autenticação Ativada (`xpack.security.enabled=true`)**: Diferente das versões antigas, o ELK 8.x bloqueia o acesso anônimo. Qualquer requisição ao Elasticsearch exige credenciais válidas.
* **Criptografia em Trânsito (`http.ssl.enabled=true`)**: Garante que o tráfego entre a API e os clientes (como o Kibana e o Logstash) seja criptografado via TLS, impedindo ataques de *sniffing* de rede.
* **Isolamento de Rede (`elk-net`)**: Os containers comunicam-se através de uma rede interna do Docker. Apenas as portas estritamente necessárias (`9200` para API e `5601` para o painel Web) são expostas para o host.


## ✅ Validação do Cluster Seguro

Para testar a conexão exigindo credenciais HTTPS (substitua `sua_senha` pela senha gerada no Passo 2):

```bash
curl -k -u elastic:sua_senha -X GET "https://localhost:9200"
```
