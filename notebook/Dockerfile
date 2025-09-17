FROM python:3.13

COPY ./requirements.txt /home/
RUN pip install -r /home/requirements.txt
RUN pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

ARG NB_UID=1000
ARG NB_GID=1000

RUN groupadd -g $NB_GID nb_user && \
    useradd -m -s /bin/bash -u $NB_UID -g $NB_GID nb_user

USER nb_user

CMD ["jupyter", "notebook", "--user", "nb_user", "--no-browser", "--ip", "0.0.0.0", "--port", "80", "--notebook-dir", "/home/nb_user", "--ServerApp.token=''", "--ServerApp.password=''"]

