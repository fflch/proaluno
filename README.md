# proaluno

Playbooks Ansible das salas Pró-Aluno da FFLCH, com a role `fflch.proaluno` e um ambiente de testes (sandbox) em Vagrant.

## Estrutura

    .
    ├── ansible.cfg, hosts, requirements.yml   # configuração dos playbooks reais
    ├── playbooks/                             # playbooks reais (fcs, gh, letras)
    ├── files/                                 # arquivos usados pelos playbooks reais
    ├── roles/fflch.proaluno/                  # role proaluno (versionada aqui)
    └── sandbox/                               # ambiente de testes com Vagrant + libvirt

As demais roles listadas nos `requirements.yml` são baixadas pelo `ansible-galaxy` para `roles/` (ignorado pelo git). A role `fflch.proaluno` não é baixada: ela é usada direto deste repositório, tanto pelos playbooks reais quanto pelo sandbox.

## Playbooks reais

Na sua máquina deve ser instalado:

    sudo apt install sshpass

Instalando as roles e rodando:

    ansible-galaxy install -r requirements.yml --force
    ansible-playbook playbooks/letras.yml

## Sandbox

Ambiente de testes com Samba DC e clientes em VMs Vagrant. Veja [sandbox/README.md](sandbox/README.md). Resumo:

    cd sandbox
    ansible-galaxy install -r requirements.yml --force
    vagrant up sambadc
    ansible-playbook playbooks/sambadc.yml
