# Heroku e Streamlit


1- Criar repositorio e copiar o link do clone:

https://github.com/silviolima07/repo_teste.git

2 - Localmente, na linha de comando criar o repositoralmente com git clone:

git clone https://github.com/silviolima07/repo_teste.git

3 - Acessar o diretório criado:

cd repo_teste

4 - Criar ou copiar os arquivos necessários pro Streamlit rodar localmente:

    setup.sh

    	mkdir -p ~/.streamlit/

	echo "\
	[server]\n\
	headless = true\n\
	port = $PORT\n\
	enableCORS = false\n\
	\n\
	" > ~/.streamlit/config.toml

	echo "\
	[general]\n\
	email = \"silcesarlima@yahoo.com.br\"\n\
	" > ~/.streamlit/credentials.toml
----------------------------------------------------
   

    Procfile

	web: sh setup.sh && streamlit run --server.enableCORS false --server.port $PORT app.py


5 - Criar o app.py d que irá rodar o streamlit.

    app.py

  import streamlit as st

def main():
    
    """Streamlit and video """
    
    st.title("Streamlit & Heroku")
    
    video_file = open('radar.mp4', 'rb')
    video_bytes = video_file.read()
    
    activities = ["Home", "Download","Medium"]
    choice = st.sidebar.radio("Menu",activities)


    if choice == activities[0]: 
        if st.sidebar.button("Video"):
            st.video(video_bytes)

    if choice == activities[1]: 
        if st.sidebar.button("Download"):
            https://drive.google.com/file/d/19FXqPi0rM2dcEOzofsfHuWL5imAbcZl9/view?usp=sharing         
             
    if choice == activities[2]:
        if st.sidebar.button("Medium"):
            https://medium.com/@gustavo_domingues/como-fazer-deploy-de-sua-aplica%C3%A7%C3%A3o-streamlit-no-heroku-5fc1d2609df7  

if __name__ == '__main__':
    main()


6 - No diretorio com os arquivos, abrir outro ambiente com pipenv

pipenv shell

7 - Arquivo Pipfile deveria ter os pacotes que o app.py irá precisar. No caso, apenas o Streamlit.
    Carregar o pacote.

pipenv install Streamlit bokeh Image
    
8 - Rodar o streamlit localmente:

    streamlit run app.py

9 - Abrir a conta no heroku e criar o app no heroku

   heroku login -i
   heroku apps   ------> Free até 5 apps
   heroku create app-st

10 - Dar o commit do codigo no github:

git add *
git commit -m "app exemplo"

git push ---- senha e conta no github

11 - Fazer o deploy no heroku

git push heroku master

12 - Caso precise remover um app no heroku

heroku destroy app-sound --> vai pedir confirmação

heroku destroy --confirm app-sound ---> só faça na presença de um adulto


abrir o link do app: https://app-st-video.herokuapp.com/