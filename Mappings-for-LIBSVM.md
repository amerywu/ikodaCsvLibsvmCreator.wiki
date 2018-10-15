LIBSVM data output from `ikodaCsvLibsvmCreator `  works closely with the [ikodaSparse](https://github.com/amerywu/ikodaSparse) package, which in turn works with Spark's ML packages.

`ikodaCsvLibsvmCreator ` LIBSVM data is saved to three files.

**A libsvm file:**

> 42.0 12:1.0 78:2.0 258:1.0 275:1.0 302:1.0 348:1.0 362:1.0 492:1.0 494:1.0 642:1.0 1325:1.0 1583:1.0 2376:1.0 2501:1.0<br>
> 42.0 151:1.0 415:1.0 907:1.0 9626:1.0<br>
> 4.0 48:1.0 211:1.0 881:1.0 6957:1.0 12667:1.0 15066:1.0

**A column/feature map:**

> 1,v_create<br>
> 2,scenario<br>
> 3,v_stimulate<br>
> 4,v_extract

In this case, the first column/feature, represented by 1 in the libsvm file, is the verb "create"

**A label/target/category map:**

> life sciences,42.0<br>
> nursing,4.0<br>
> business,16.0

