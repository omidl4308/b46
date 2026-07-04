# b46
SELECT
    DATE_TRUNC('day', block_time) AS day,
    COUNT(*) AS transactions,
    'Ethereum' AS chain
FROM ethereum.transactions
GROUP BY 1

UNION ALL

SELECT
    DATE_TRUNC('day', block_time) AS day,
    COUNT(*) AS transactions,
    'Base' AS chain
FROM base.transactions
GROUP BY 1

ORDER BY day;
