FROM mhubai/base:latest

LABEL authors="vprudente@bwh.harvard.edu"

# download model weights
# RUN wget https://zenodo.org/<TODO> -O /app/models/model_v2.pt

# clone mhub implementation
ARG MHUB_MODELS_REPO
RUN buildutils/import_mhub_model.sh thymus_segmentator ${MHUB_MODELS_REPO}

# Default run script
ENTRYPOINT ["mhub.run"]
CMD ["--workflow", "default"]