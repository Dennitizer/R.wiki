R Cheatsheet :

# installing a package
install.packages("PackageName")

# loading a package
library(PackageName)

# assign to variable
name <- 10
# list variable
ls()
# remove variable
rm(name)
# compare equal 
identical(o, p)

# vectors
codes <- c(italy=380,canada=124,egypt=818)

# or
codes <- c("italy"=380,"canada"=124,"egypt"=818)

# or
codes <- c(380,124,818)
country <- c("italy","canada","egypt")
names(codes) <- country
codes

# sequence jump 1
seq(1,10)
#or
1:10

# sequence jump 2
seq(1,10,2)

# subsetting
codes[2]
codes[c(1,3)]
codes[1:2]
codes["canada"]
codes["egypt","italy"]

# coercion
# input of x = num, str, num
x <- c(1,"cancada",3)
# output the content of x
print(x)
# output the class of x
class(x)

# input num 1:5
x <- 1:5
# convert to character class
y <- as.character(x)
# output the content of y
print(y)
# convert to numeric class
as.numeric(y)
# input as int
x <- 3L

# input of x str then convert to numeric
x <- c("1","b","2")
as.numeric(x)