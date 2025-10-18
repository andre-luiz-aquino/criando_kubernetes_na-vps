Guia de Replicação: K3s, ArgoCD e HTTPS (Cloudflare DNS-01)

Este documento detalha o processo completo de configuração de um ambiente de Kubernetes com acesso seguro via HTTPS, utilizando K3s, ArgoCD, Ingress-NGINX, Cert-Manager e validação DNS-01 com Cloudflare.

1. Preparação Inicial da VPS e do Domínio

VPS (Servidor Virtual): Garanta que a sua VPS (Ubuntu/Debian) esteja limpa e com acesso sudo.

DNS A Record: No painel da Cloudflare, crie um registro A apontando o subdomínio desejado (argocd.andreaquino.cloud) para o endereço IP público da sua VPS.

2. Instalação Automática (Script)

Execute o script instalar_argocd_pronto.sh na sua VPS como superusuário. Este script instala e configura:

K3s: Instala a distribuição leve do Kubernetes, desabilitando o Traefik padrão.

Helm: Instala o gerenciador de pacotes.

Ingress-NGINX: Instala o controlador de entrada.

Cert-Manager: Instala o controlador de certificados.

ClusterIssuer: Cria o objeto ClusterIssuer para o Let's Encrypt usando o método HTTP-01 (posteriormente modificado para DNS-01).

ArgoCD: Instala o servidor de CD.

Ingress: Cria o Ingress para expor o ArgoCD no domínio configurado e solicita o certificado SSL.

Comando de Execução:

sudo ./instalar_argocd_pronto.sh


3. Configuração da Validação Cloudflare (DNS-01)

O método HTTP-01 (padrão no script) falhará, pois o ArgoCD precisa de DNS-01.

3.1. Gerar Token da Cloudflare

Acesse o painel da Cloudflare > Meu Perfil > API Tokens.

Crie um Token Personalizado com a seguinte permissão, que é OBRIGATÓRIA para o Cert-Manager:

Permissão: Zona / DNS / Editar

Recursos da Zona: Zona Específica (seu-dominio.cloud)

3.2. Atualizar o Secret do Kubernetes

Codifique o Token gerado em Base64 na sua VPS (substitua TOKEN_AQUI):

echo -n "TOKEN_AQUI" | base64


Atualize o arquivo cloudflare_secret.yaml no Canvas com o valor Base64 gerado:

# cloudflare_secret.yaml
apiVersion: v1
kind: Secret
# ... metadata ...
data:
  api-token: SEU_VALOR_BASE64_AQUI


Aplique o Secret no Kubernetes e delete o certificado falho para forçar um novo ciclo:

kubectl apply -f cloudflare_secret.yaml
kubectl delete certificate -n argocd argocd-server-tls


4. Correção de Roteamento de Rede (HostPort)

Para resolver o erro 521 e o problema de roteamento do K3s/NodePort, modificamos o Ingress Controller para usar HostPort.

Aplique o Patch HostPort:

kubectl -n ingress-nginx patch deployment ingress-nginx-controller --type='json' -p='[{"op": "add", "path": "/spec/template/spec/containers/0/ports/0/hostPort", "value": 80}, {"op": "add", "path": "/spec/template/spec/containers/0/ports/1/hostPort", "value": 443}]'


Aguarde o novo Pod (ingress-nginx-controller-...) ficar Running.

5. Correção de Firewall (Erro 521)

O erro Cloudflare 521 indica que a porta 443 está bloqueada no caminho do Cloudflare para a VPS.

Firewall Interno (UFW): Abra as portas no firewall do sistema operacional:

sudo ufw allow 80/tcp
sudo ufw allow 443/tcp


Firewall do Provedor: CRUCIALMENTE, abra as portas 80/TCP e 443/TCP no painel de segurança/firewall do seu provedor de VPS (AWS Security Groups, DigitalOcean Firewall, etc.).

6. Verificação Final e Acesso

Verifique o Certificado:

kubectl get certificate -n argocd argocd-server-tls
# O status deve ser READY: True


Acesse o ArgoCD:

[https://argocd.andreaquino.cloud](https://argocd.andreaquino.cloud)


Obtenha a Senha Inicial:

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d


Usuário: admin | Senha: (obtida acima)
