## Open the folder in VS Code, also Open Docker Desktop
This app predicts the species of the flower on the basis of multiple parameters. The model use for prediction is random forest.

1. Run the command to build the docker app:
`docker build -t iris-app -f dockerfile .`

2. Run the docker app at port 4000:
`docker run --rm -p 4000:4000 --name iris-app iris-app`

3. Open `http://localhost:4000/predict` in your browser, try different values for sepal and petal - length and width

4. Otherwise you can curl from terminal itself to verify the working:
`curl -X POST \
  -F "sepal_length=5.1" \
  -F "sepal_width=3.5" \
  -F "petal_length=1.4" \
  -F "petal_width=0.2" \
  http://localhost:4000/predict`