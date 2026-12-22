# Accuknox_Assignment_SAi by Shishir Negi
[This is actually the Assesment for AI Security profile in Accuknox]

## Setup
- Python version: [3.12.4]
- Install: `pip install -r requirements.txt`

## Q1: Books API to SQLite
**What it does:** [Here Im extracting data from api and storing it into sqlite3]
**How to run:** [api_to_sqlite.ipynb is a notebook file and Run each Section]
**Approach:** [We use request.get the Response than check what is the status of the response then store the json format of response in data then extract the essential info from that and add in sqlite3 using SQL]
**Assumptions:** [API is of Open Library , to Extract all cybersecurity files, Provide essential Constraint to the Headings]

## Q2: Student scores and bar chart
**What it does:** [Extract Scores from the json file and then perform data Cleaning and at the end calculate the Average ]
**How to run:** [student_score.ipynb is a notebook file and Run each Section]
**Approach:** [Extract data from json and then perform data cleaning(Handle Missing Values,removeing unesscary values) and Calculate the average]
**Assumptions:** [Created a json file , random marks even some places given string and -ve values, Records ko drop kar diya ]
**Result:** [average=68.79]
<img width="1637" height="707" alt="image" src="https://github.com/user-attachments/assets/c6b225f4-7573-48ee-ba87-f0d488f6fd92" />


## Q3: CSV to SQLite
**What it does:** [extraxt Data from Csv to stroing it into sqlite3]
**How to run:** [csv_to_sqlite.ipynb is a notebook file and Run each Section]
**Approach:** [Here Extract Data from csv using Request and then Store it in  SQLite]
**Assumptions:** [kaun si rows skip hoti hain, duplicate ka rule]

## Q4 and Q5
- Most complex Python code: [for k in range (20):
  #forward pass
  ypred=[n(x) for x in xs]
  loss=sum((yout-ygt)**2 for ygt,yout in zip(ys,ypred))   # loss calculate
  #backward pass
  for p in n.parameters():
        p.grad = 0.0    # purane grad ko 0 karo
  loss.backward()       # backward

  for p in n.parameters():
    p.data+=-0.05*p.grad   #gradient descent
  print(k,loss.data)]
- Most complex database code: [class vectordb:
    def __init__(self,collection_name:str="pdf_documents",persist_directory:str="../Vectordb"):
        self.collection_name=collection_name
        self.persist_directory=persist_directory
        self.client=None
        self.collection=None
        self._intialize_store()
    def _intialize_store(self):
        try:
            os.makedirs(self.persist_directory,exist_ok=True)
            self.client=chromadb.PersistentClient(path=self.persist_directory)
            self.collection=self.client.get_or_create_collection(
                name=self.collection_name,
                metadata={"description":"","hnsw:space":"cosine"}
            )
        except Exception as e:
            print("ERROR {e}")
            raise
    def add_document(self,documents=List[Any],embeddings=np.ndarray):
        if len(documents)!=len(embeddings):
            print("ERROR becoz len of embeddings and documents are not same")
        print("adding documents of length{len(documents)}")
        ids=[]
        metadatas=[]
        document_text=[]
        embedding_text=[]

        for i,(docs,embedding) in enumerate(zip(documents,embeddings)):
            docs_id=f"doc_{uuid.uuid4().hex[:8]}_{i}"
            ids.append(docs_id)

            # metadata=dict(docs.metadata)
            metadata = {k: v for k, v in docs.metadata.items()
            if isinstance(v, (str, int, float, bool))} #k is key and value isinstance built in func is it instance of here v does not come in this 4 class then it will get skipped
            metadata['doc_index']=i
            metadata['content_length']=len(docs.page_content)
            metadatas.append(metadata)

            document_text.append(docs.page_content)

            embedding_text.append(embedding.tolist())
        try:
            self.collection.add(
                ids=ids,
                embeddings=embedding_text,
                metadatas=metadatas,
                documents=document_text
            )
            print("successful added")
        except Exception as e:
            print(f"value error {e}")
vector=vectordb()
vector]

## Assignment 2 and 3
- Answers: [Both are present in the repositories by the name of problem statement 1 and problem statement 2]
- Proud project: [https://github.com/shishirnegi/Docs_Q-A_RAG_System]
