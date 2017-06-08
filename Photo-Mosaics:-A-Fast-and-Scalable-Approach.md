### Photo Mosaics: A Fast and Scalable Approach

*Written by: Alessia Nardotto, Catherine Bowen, Claire Foran, Eimear Foley, Gabrielle Stephanov and Barry O' Sullivan  
{alessia.nardotto | catherine.bowen | claire.foran | eimear.foley | gabrielle.stephanov }@insight-centre.org*

### Abstract 

A photo mosaic is an approximation of an image using a given set of images This problem was formulated from the work previously achieved on [domino portraits](http://pagesperso.g-scop.grenoble-inp.fr/%7Ecambazah/page2/assets/domino_final.pdf) by a team of researchers from the [Insight Centre for Data Analytics](https://www.insight-centre.org/). Photo mosaics have been generated most often using integer linear programming techniques that provide optimal solutions, but these can be slow and do not scale well to larger mosaics. In this paper we propose an approach that overcomes these limitations and efficiently provides high quality portraits.

### 1. Introduction 

Our approach combines image processing with combinatorial optimization and constraint programming. Our problem was originally viewed as a strict assignment problem, however to provide a scalable model we accepted duplicate images giving a subsequent optimal solution and empirically, it can be shown the results were both a reduction in search time and a high quality photo mosaic. 

### 2. Cost Matrix 

A set of images can be condensed into a set of RGB values which we used to produce a photo mosaic. Similarly, we break down the photo we wish to make a mosaic of into a set of RGB values. In order to find the optimal solution, a combinated weighted Euclidean distance formula is used to calculate the colour distances between two RGB values to create an optimal matching between images and tiles of the chosen photo. 

![alt text](https://github.com/CatherineBowen/photomosaic/blob/master/formula.png "formula")   

*Figure 1. Combinated Weighted Euclidean Distance formula*

The output of this function is a cost matrix which forms the input of our Numberjack constraints model. 

### 3. Constraints Model 

Numberjack[1] is a modelling package written in Python for constraint programming. Our Numberjack model takes the cost matrix and calculates the cheapest cost using the C solver SCIP. It was shown by experiment that as the size of the problem was increased, the search time grew exponentially. In order to overcome this limitation we allowed duplicates under a relaxed assignment problem. 

Our model produces a boolean matrix which is flattened into a list of co-ordinates for the program to slot a given image from the set of images to its best match given every other match in the tiles of the chosen photo.  

    def get_model(param):

    N = len(param['inputtable'])
    costmatrix = param['inputtable']
    x = len(costmatrix[0])
    # NxN Matrix of booleans
    matrix = Matrix(N, x)
    # The overall cost of the chosen cells in 'matrix' times their
    # corresponding cost in the 'inputtable'
    cost = Sum([Sum(matrix[i], costmatrix[i]) for i in range(N)])

    model = Model(
        # finding minimum cost
        Minimize(cost),
        # only one chosen value per row
        [Sum(row) == 1 for row in matrix.row],
        # only one chosen value per column
        # [Sum(col) <= 20 for col in matrix.col]
    )

    return matrix, cost, model
  
### 4. Image Processing 

Pillow[2], a fork of Python Imaging Library, provided us with the image manipulation tools to produce a high quality mosaic image. After experimenting, we concluded that blending the original photo with the mosaic image at a chosen opacity and using edge-enhancement resulted in  clearer definition and higher precision making of the photo mosaic.   

### 5. Evaluation 

This approach provides optimal solutions. However, higher quality solutions e.g. a mosaic made of 5,000 images, can only be produced if the user is willing to allow for a longer period of time. It was also noted through experimentation, that the quality of the images used to create the mosaic was the greatest factor in determining the quality of the completed mosaic. Similarly, images that contained large block of one colour or those which had no distinguishable average colour were a factor in determining the quality of the completed mosaic also.   

![alt text](https://github.com/CatherineBowen/photomosaic/blob/master/lion1.png)  
*Figure 2. Original Photo*  
       
![alt text](https://github.com/CatherineBowen/photomosaic/blob/master/lion2.jpg)  
*Figure 3. Photo Mosaic using 1600 images (40x40)*

### APIs

[Facebook API](https://developers.facebook.com/docs/javascript)  
[Flickr API](https://stuvel.eu/flickrapi)

### 6. Acknowledgments 

This publication has emanated from research conducted with the financial support of Science Foundation Ireland (SFI) under the SFI Scholarship Program. 

### 7. References 
[1]: http://numberjack.ucc.ie/   
[2]: https://python-pillow.org/
1. http://numberjack.ucc.ie/   
2. https://python-pillow.org/