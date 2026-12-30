def unique_numbers(nums):
    freq = {}
    temp = []

    for num in nums:
        if num in freq:
            freq[num] += 1
        else:
            freq[num] = 1

    for num in nums:
        if freq[num] == 1:
            temp.append(num)
    return temp
    


nums = list(map(int, input().split(',')))

print(unique_numbers(nums))




