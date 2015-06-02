# Comandos git

status (ver o estado)

```git status```

pull (obter a versao actual do código e juntá-la ao que já existe)

    git pull origin master
    git pull origin <nome_do_branch>

add (adicionar ficheiros à lista de ficheiros a fazer commit)

    git add ficheiro
    
commit (registar uma alterção no código, deve-se dar uma descrição do que se alterou)

    git commit -m "descrição"
    
commit -a (adiciona todos os ficheiros e faz commit)

    git commit -a -m "descrição"
    
branches e merging: http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging

push (enviar para o servidor)

    git checkout <nome_do_branch>
    git push origin <nome_do_branch>

# Tutorial:

Usar sempre o próprio branch. Para criar o branch usar
    
    git branch <nome_do_novo_branch>

Para mudar para um branch usar:

    git checkout <nome_do_branch>

Depois de fazer alterações e fazer commit como está escrito acima, para enviar as informações para o servidor faz-se:

    git push origin <nome_do_branch_que_se_esta_a_usar>

#### **Para importar coisas dos outros repositórios**

**Notas:**

* não fazer merge do próprio branch.
* se der um erro tipo ```Unlink of file 'relatorio/relatorio.pdf' failed. Should I try again? (y/n)``` é porque o ficheiro está a ser usado, basta fechar o editor de LaTeX ou o que estiver a usar o ficheiro.

**O Tutorial**

* Fazer commit
* Actualizar informações de todos os branches (menos do próprio):

```
git fetch --all
git merge origin/107
git merge origin/60
git merge origin/cajanelas
```

* SE der erros de merge:

* * corrigir individualmente cada ficheiro usando o editor de texto

* * no ficheiro que deu um merge conflict aparece uma cena tipo:

```
    the number of planets are
    <<<<<<< HEAD
    nine
    =======
    eight
    >>>>>>> branch-a
```

* * basta ir ao ficheiro e fazer a junção manualmente (removendo as linhas do <<<<<<< ======= >>>>>>>)

```
    the number of planets are
    eleven
```

* * fazer git add a cada um dos ficheiros que tiveram erros de merge

* * ```git status```

* * se alguma coisa não estiver bem, meter bem

```git commit -m "merge"```
