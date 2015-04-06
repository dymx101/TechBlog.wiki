[Original Address](http://www.cocoanetics.com/2013/08/variable-sized-items-in-uicollectionview/)


UICollectionView was added last year with iOS 6 and to this date I had no real chance to get acquainted with it since most of my apps were still supporting iOS 5. Doing a fresh app only supporting the latest iOS version finally allowed me to dig into it and share the journey with you.

The special scenario we want to look at today is how we could configure variable-sized collection view cells for items like tags. We want to have the cells adjust their size automatically based on the tag string and ideally we don’t want to have to write any layout code for determine the needed sizes.

Please forgive if the following has a few places where I stumbled. It is these temporary snags that I believe you learn from the most, so I left them in the final article.


## Basic Training

We start out with a fresh project from the “Single View Application” template. On the ViewController.xib we add a UICollectionView to fill the entire view.

![Fig 1](http://www.cocoanetics.com/files/Screen-Shot-2013-08-30-at-08.49.43.png)

The Collection View – identical to it’s grandfather UITableView – has a `delegate` and a `dataSource` outlet which we connect to “File’s Owner”, which is the ViewController class. This puts our view controller also in charge of the collection view’s contents and interactions. We also need an outlet for a reference to the collection view, so we add that with the assistant editor. The outlet property we add to ViewController.h can be weak because being a subview of the ViewController’s view means it is also sufficiently retained.


## Cells

For the content we need to design a prototype cell. If you’re using the collection view in a view controller’s XIB you have to register it for use in the collection view in code. If you add a collection view inside a storyboard you create prototype cells inside the collection view’s area and thus won’t have to register the cell identifier. Since we started without a story board, let’s proceed with the manual steps.

We create a prototype cell in Interface Builder, give it a white background, add a UILabel and add some constraints to link the edges with the superview’s edges, 5 points distance. From the Editor menu we choose “Size to Fit Content” for the Label because we want the label text to determine the item size. We’ll see later if that works as we think.

![Fig 2](http://www.cocoanetics.com/files/Screen-Shot-2013-08-30-at-09.09.44.png)

We set the Identifier to “TagCell” so that we can reference our design.

Here we hit the first snag. If you are not using story boards there is no way to get the collection view to use a Collection View Cell from the same NIB file. These are the two methods available for registering a cell design:

– registerClass:forCellWithReuseIdentifier:
– registerNib:forCellWithReuseIdentifier:

The first instantiates a certain class to be used for a given reuse identifier. This we would use if we created the cell’s view hierarchy entirely in code. The second requires a NIB and thus requires that the cell needs to be the only item in this NIB. This is the second important reason why it is way less work using Collection Views with storyboards, to avoid this hassle.

To remedy this we create a new “**empty Interface Builder Document**”, which we name TagCollectionViewCell. Thankfully we can simply CMD+X the cell design from one ViewController NIB and CMD+V it into the empty document.

![Fig 3](http://www.cocoanetics.com/files/Screen-Shot-2013-08-30-at-09.30.21.png)

Next we’ll try to register the cell for use in the collection view and want to see a number of items displayed.


## Registering the Cell Design

We need to register the NIB to be used whenever we want a cell for identifier “TagCell”, so we add the following to ViewController.m in the viewDidLoad section.

    UINib *cellNib = [UINib nibWithNibName:@"TagCollectionViewCell" bundle:nil];
    [self.collectionView registerNib:cellNib forCellWithReuseIdentifier:@"TagCell"];

We only need to implement more methods belonging to the UICollectionViewDataSource protocol to get something to show.


        #pragma mark - UICollectionView

        - (NSInteger)collectionView:(UICollectionView *)collectionView numberOfItemsInSection:(NSInteger)section
        {
            return 100;
        }

        - (UICollectionViewCell *)collectionView:(UICollectionView *)collectionView cellForItemAtIndexPath:(NSIndexPath *)indexPath
        {
            UICollectionViewCell *cell = [collectionView dequeueReusableCellWithReuseIdentifier:@"TagCell" forIndexPath:indexPath];
            
            return cell;
        }

Launching the app now, we see 100 items all using our – probably not award-winning – cell design.

![Fig 4](http://www.cocoanetics.com/files/Screen-Shot-2013-08-30-at-09.49.28.png)

The first observation to make is that all cells have the same size, 50x50 points to be exact. This comes from us not changing the default values in Interface Builder.

![Fig 5](http://www.cocoanetics.com/files/Screen-Shot-2013-08-30-at-09.52.05.png)

But before we proceed to giving the cells individual sizes, let’s first improve the design a bit. We remove the white background, add a new TagCollectionViewCell class and specify this as the cell’s class.

_To Be Continued_