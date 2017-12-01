
    List<Integer> numbers = Arrays.asList( 4, 8, 15, 16, 23, 42 );
    return numbers.stream()
        .map( n -> n.toString() )
        .collect( Collectors.joining( "," ) );

    Collector.of(
        Supply a result container,
        Accumulate items as they appear,
        Combine / Reduce two result containers,
        Finish / Convert to the type you want
    );


    Collector.of(  
        () -> new int[1],
        (result, article) -> result[0] += article.getWordCount(),
        (result1, result2) -> {
            result1[0] += result2[0];
            return result1;
        },
        total -> total[0] 
        );