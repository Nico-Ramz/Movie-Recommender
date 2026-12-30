# Movie Recommender

Sistema web de recomendación de películas basado en contenido (*Content-Based Filtering*), desarrollado en Python con **Scikit-learn**, **Pandas**, **Altair** y **Streamlit**.

**Demo en vivo:** https://movie-recommender-pn93exaz6cya8tr39zmhgq.streamlit.app/

## Características

- Recomendación de títulos similares mediante un modelo preentrenado (`best_model.pkl` + `recommender_module.py`).
- Interfaz web interactiva con **Streamlit** y visualizaciones con **Altair**.

## Ejecución local

```bash
pip install -r requirements.txt
pip install streamlit pandas altair requests
streamlit run Movies.py
```
